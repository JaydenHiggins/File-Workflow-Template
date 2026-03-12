# Django Development Patterns

## Models

### Field Types
Choose the most specific field type: `EmailField` over `CharField`, `URLField` over `TextField`. Django validates at the form/serializer level based on field type.

### Managers and QuerySets
Custom managers encapsulate common queries:
```python
class PublishedManager(models.Manager):
    def get_queryset(self):
        return super().get_queryset().filter(status="published")

class Article(models.Model):
    objects = models.Manager()  # Default
    published = PublishedManager()
```
For chainable filters, define custom QuerySet methods and use `as_manager()`:
```python
class ArticleQuerySet(models.QuerySet):
    def published(self):
        return self.filter(status="published")
    def by_author(self, author_id):
        return self.filter(author_id=author_id)

class Article(models.Model):
    objects = ArticleQuerySet.as_manager()
# Usage: Article.objects.published().by_author(1)
```

### Signals — Use Sparingly
Signals (`post_save`, `pre_delete`) create invisible coupling. Prefer:
- Overriding `save()` for simple side effects on the model itself.
- Service functions for complex business logic that involves multiple models.
- Signals only for truly decoupled, cross-app events (e.g., audit logging, cache invalidation).

## Views

### Function-Based Views (FBVs)
Best for simple, one-off endpoints or when you need full control over the flow:
```python
@api_view(["GET", "POST"])
@permission_classes([IsAuthenticated])
def article_list(request):
    if request.method == "POST":
        serializer = ArticleSerializer(data=request.data)
        serializer.is_valid(raise_exception=True)
        serializer.save(author=request.user)
        return Response(serializer.data, status=201)
    articles = Article.objects.published()
    return Response(ArticleSerializer(articles, many=True).data)
```

### Class-Based Views (CBVs)
Best for standard CRUD with shared patterns. Use when you need DRY mixins:
```python
class ArticleViewSet(ModelViewSet):
    queryset = Article.objects.all()
    serializer_class = ArticleSerializer
    permission_classes = [IsAuthenticated]
    filterset_fields = ["status", "author"]

    def perform_create(self, serializer):
        serializer.save(author=self.request.user)
```
When a ViewSet does too much magic, drop to `APIView` or FBV for clarity.

## Django REST Framework

### Serializers
- **ModelSerializer**: Auto-generates fields from model. Use for standard CRUD.
- **Serializer**: Manual field definitions. Use when the shape differs significantly from the model.
- Always specify `fields` explicitly. Never use `fields = "__all__"` in production — it exposes new fields unintentionally.

### Permissions
```python
class IsOwnerOrReadOnly(BasePermission):
    def has_object_permission(self, request, view, obj):
        if request.method in SAFE_METHODS:
            return True
        return obj.author == request.user
```
Stack permissions: `permission_classes = [IsAuthenticated, IsOwnerOrReadOnly]`. All must pass.

### Pagination
Set globally in settings, override per view:
```python
REST_FRAMEWORK = {
    "DEFAULT_PAGINATION_CLASS": "rest_framework.pagination.PageNumberPagination",
    "PAGE_SIZE": 20,
}
```

## Admin Customization

```python
@admin.register(Article)
class ArticleAdmin(admin.ModelAdmin):
    list_display = ["title", "author", "status", "created_at"]
    list_filter = ["status", "created_at"]
    search_fields = ["title", "body"]
    readonly_fields = ["created_at"]
    actions = ["mark_published"]

    @admin.action(description="Mark selected as published")
    def mark_published(self, request, queryset):
        queryset.update(status="published")
```
Admin is for internal tools. Do not build customer-facing features on top of it.

## Testing

### TestCase Patterns
```python
class ArticleTests(APITestCase):
    def setUp(self):
        self.user = User.objects.create_user("test", password="pass")
        self.client.force_authenticate(self.user)

    def test_create_article(self):
        response = self.client.post("/api/articles/", {"title": "Test", "body": "Content"})
        self.assertEqual(response.status_code, 201)
        self.assertEqual(Article.objects.count(), 1)
```

### factory_boy
Avoid creating test data manually. Use factories:
```python
class ArticleFactory(factory.django.DjangoModelFactory):
    class Meta:
        model = Article
    title = factory.Sequence(lambda n: f"Article {n}")
    author = factory.SubFactory(UserFactory)
    status = "draft"
```

### Query Counting
Catch N+1 regressions:
```python
with self.assertNumQueries(2):
    response = self.client.get("/api/articles/")
```

## Common Mistakes

1. **N+1 queries**: Use `select_related()` for ForeignKey/OneToOne, `prefetch_related()` for ManyToMany/reverse FK. Use django-debug-toolbar or `assertNumQueries` to catch these.
2. **Fat models vs services**: Business logic that spans multiple models or external services belongs in service functions, not model methods. Keep models focused on data access and validation.
3. **Signal hell**: Signals that trigger other signals create debugging nightmares. Keep the chain short and documented.
4. **Unindexed query fields**: Add `db_index=True` to fields used in `filter()`, `order_by()`, and `exclude()`. Use `Meta.indexes` for composite indexes.
5. **Exposing all fields**: Always whitelist serializer fields. A migration adding a sensitive field should not auto-expose it via the API.
6. **Not using transactions**: Wrap multi-step writes in `transaction.atomic()` to prevent partial updates on failure.
7. **Migrations in the wrong order**: Always run `makemigrations` before committing. Merge migration conflicts promptly.
