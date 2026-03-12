# Data Visualization Skill

## Tool Selection

| Tool | Language | Strength | Use when |
|------|----------|----------|----------|
| D3.js | JavaScript | Maximum control, custom viz | Unique/novel visualizations |
| Chart.js | JavaScript | Simple charts, fast setup | Standard charts, quick dashboards |
| Recharts | React | D3-powered React components | React apps needing charts |
| Plotly | Python/JS | Interactive, scientific | Data exploration, notebooks |
| Matplotlib | Python | Publication-quality static | Reports, papers, scripts |
| Seaborn | Python | Statistical visualization | EDA, distribution analysis |
| Observable Plot | JavaScript | Grammar of graphics for web | Exploratory data viz on web |

**Decision flow:** Need a bar/line/pie chart in React? Recharts. Need something custom or novel? D3. Doing data analysis in Python? Matplotlib/Seaborn. Need interactivity in a notebook? Plotly.

## Chart Type Selection

| Data relationship | Chart type | Notes |
|------------------|------------|-------|
| Comparison across categories | Bar chart (vertical) | Most versatile, default choice |
| Comparison with long labels | Bar chart (horizontal) | Labels readable without rotation |
| Trend over time | Line chart | Connect data points chronologically |
| Part of whole | Pie/donut (2-5 slices only) | Use stacked bar if more than 5 categories |
| Correlation between 2 variables | Scatter plot | Add trendline if relationship exists |
| Distribution | Histogram or box plot | Histogram for shape, box plot for comparison |
| Density/frequency | Heatmap | Good for time-of-day patterns, matrices |
| Geographic | Choropleth or dot map | Choropleth for regions, dots for points |
| Hierarchical | Treemap | Part-of-whole with hierarchy |
| Flow/connections | Sankey diagram | Show movement between states |

## Design Principles

**Label everything:** Axes need labels with units. Charts need titles. Data points need context. If someone can't understand the chart without your verbal explanation, it's not done.

**Start y-axis at 0** for bar charts. Truncating the axis exaggerates differences. Exception: line charts showing small changes in large values (stock prices).

**Use color meaningfully:**
- Same color = same category across all charts on a page
- Use sequential palettes (light to dark) for continuous data
- Use diverging palettes (two hues) for data with a meaningful midpoint
- Limit to 5-7 colors max. Beyond that, use small multiples instead.

**Remove chartjunk:** No 3D effects, no unnecessary gridlines, no decorative elements. Data-ink ratio should be high: most of the ink should represent data.

**Sort meaningfully:** Bar charts should usually be sorted by value (largest to smallest), not alphabetically, unless there's a natural order (months, age groups).

## Color-Blind Friendly Palettes

Avoid red-green combinations. Safe palettes:
- **Categorical:** blue, orange, green, red, purple, brown (ColorBrewer Set2)
- **Sequential:** single hue light-to-dark (Blues, Greens, Oranges)
- **Diverging:** blue-to-red through white, or brown-to-teal
- Test with: Coblis color blindness simulator or Chrome DevTools vision emulation

## Responsive Charts

- Use `viewBox` for SVG-based charts (D3), not fixed width/height
- Listen to `ResizeObserver` for container size changes
- Reduce labels and annotations on smaller screens
- Consider showing a simplified version on mobile (fewer data points, larger touch targets)

## Accessibility

- Provide a data table as an alternative to every chart
- Add descriptive `alt` text: "Bar chart showing sales by region. East leads with $4.2M."
- Use patterns (stripes, dots) in addition to color to distinguish categories
- Ensure text in charts meets contrast requirements (4.5:1)
- Make interactive elements keyboard navigable

## Animation in Visualization

**When to animate:**
- Transitions between data states (updating a chart with new data)
- Staggered reveals for storytelling (show one series at a time)
- Drawing attention to a specific change (highlight a spike)

**When NOT to animate:**
- Initial load of a static dashboard (just show the data)
- Every chart on a page (visual noise)
- When it delays the user from reading the data

**Transition best practices:**
- Duration: 300-500ms for data transitions
- Easing: ease-in-out for most transitions
- Object constancy: same data point should animate smoothly to its new position, not disappear and reappear
- In D3: use `.transition().duration(400)` with key functions for object constancy

## Common Mistakes

- Using pie charts with 8+ slices (use a bar chart)
- Rainbow color scales (perceptually uneven, colorblind-unfriendly)
- Dual y-axes (confusing and easy to mislead; use two charts instead)
- Not explaining what the visualization shows (add a subtitle or annotation)
- Over-plotting scatter plots (use transparency, hex bins, or sampling)
