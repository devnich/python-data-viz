- [<span class="toc-section-number">1</span> Orientation](#orientation)
  - [<span class="toc-section-number">1.1</span> Review](#review)
  - [<span class="toc-section-number">1.2</span> Why do we plot?](#why-do-we-plot)
  - [<span class="toc-section-number">1.3</span> A brief history of plotting in Matplotlib](#a-brief-history-of-plotting-in-matplotlib)
- [<span class="toc-section-number">2</span> Plotting with Matplotlib](#plotting-with-matplotlib)
  - [<span class="toc-section-number">2.1</span> The basic plot](#the-basic-plot)
  - [<span class="toc-section-number">2.2</span> Two kinds of plotting objects](#two-kinds-of-plotting-objects)
  - [<span class="toc-section-number">2.3</span> (Optional) Figure display and re-display](#optional-figure-display-and-re-display)
  - [<span class="toc-section-number">2.4</span> The lifecycle of a custom plot](#the-lifecycle-of-a-custom-plot)
  - [<span class="toc-section-number">2.5</span> Complex plots](#complex-plots)
- [<span class="toc-section-number">3</span> Fast visualization and theming with Seaborn](#fast-visualization-and-theming-with-seaborn)
  - [<span class="toc-section-number">3.1</span> Seaborn is a nice way to look at your data](#seaborn-is-a-nice-way-to-look-at-your-data)
  - [<span class="toc-section-number">3.2</span> Seaborn makes it easy to use preset styles](#seaborn-makes-it-easy-to-use-preset-styles)
  - [<span class="toc-section-number">3.3</span> The Seaborn plot uses Matplotlib under the hood](#the-seaborn-plot-uses-matplotlib-under-the-hood)
  - [<span class="toc-section-number">3.4</span> Box Plots and Swarm Plots](#box-plots-and-swarm-plots)
  - [<span class="toc-section-number">3.5</span> Bar Charts](#bar-charts)
  - [<span class="toc-section-number">3.6</span> Palmer Archipeligo Penguin Data](#palmer-archipeligo-penguin-data)
  - [<span class="toc-section-number">3.7</span> Grouped bar plot](#grouped-bar-plot)
  - [<span class="toc-section-number">3.8</span> (Optional) Scatterplot with categorical variables](#optional-scatterplot-with-categorical-variables)
  - [<span class="toc-section-number">3.9</span> Multiple linear regression](#multiple-linear-regression)
  - [<span class="toc-section-number">3.10</span> Scatterplot Matrix](#scatterplot-matrix)
  - [<span class="toc-section-number">3.11</span> Histograms showing variation within each species](#histograms-showing-variation-within-each-species)
  - [<span class="toc-section-number">3.12</span> Joint kernel density estimate](#joint-kernel-density-estimate)
  - [<span class="toc-section-number">3.13</span> Paired density and scatterplot matrix](#paired-density-and-scatterplot-matrix)
  - [<span class="toc-section-number">3.14</span> (Optional) There are many styling options](#optional-there-are-many-styling-options)
  - [<span class="toc-section-number">3.15</span> (Optional) Histograms](#optional-histograms)
- [<span class="toc-section-number">4</span> Visualization Strategy](#visualization-strategy)
  - [<span class="toc-section-number">4.1</span> Read the docs](#read-the-docs)
  - [<span class="toc-section-number">4.2</span> Workflow strategy](#workflow-strategy)
- [<span class="toc-section-number">5</span> (Optional) How Matplotlib works](#optional-how-matplotlib-works)
  - [<span class="toc-section-number">5.1</span> Understanding Matplotlib](#understanding-matplotlib)
  - [<span class="toc-section-number">5.2</span> Matplotlib object syntax](#matplotlib-object-syntax)

# Orientation

## Review

1.  Python orientation
2.  Jupyter orientation

## Why do we plot?

## A brief history of plotting in Matplotlib

1.  Multiple interfaces
2.  Local graphs and global settings
3.  Matplotlib is the substrate for higher-level libraries
4.  Drawing things is verbose in any language

# Plotting with Matplotlib

## The basic plot

``` python
import matplotlib.pyplot as plt
fig, ax = plt.subplots()

time = [0, 1, 2, 3]
position = [0, 100, 200, 300]

ax.plot(time, position)
```

## Two kinds of plotting objects

``` python
type(fig)
```

``` python
print(type(fig))
print(type(ax))
```

- Figure objects handle display, printing, saving, etc.
- Axes objects contain graph information

## (Optional) Figure display and re-display

1.  Show figure inline (Jupyter Lab default)

    ``` python
    fig.figure
    ```

2.  Show figure in a separate window (command line default)

    ``` python
    fig.show()
    ```

3.  Clear previous chart settings before customizing new figure

    ``` python
    plt.clf()
    ```

## The lifecycle of a custom plot

1.  Import data

    ``` python
    import matplotlib.pyplot as plt
    import pandas as pd

    df = pd.read_csv("data/gapminder_long.csv")

    df.head()
    ```

2.  Extract x and y variables from dataset

    ``` python
    x = df[df["country"] == "Afghanistan"]["year"]
    y = df[df["country"] == "Afghanistan"]["gdpPercap"]
    ```

3.  Create a basic plot

    ``` python
    # Draw plot
    fig, ax = plt.subplots()
    ax.plot(x, y)
    ```

4.  Show available styles

    ``` python
    # What are the global styles?
    plt.style.available
    ```

    ``` python
    # Set a global figure style
    plt.style.use("dark_background")

    # The style is only applied to new figures, not pre-existing figures
    fig.figure
    ```

    ``` python
    # Re-creating the figure applies the new style
    fig, ax = plt.subplots()
    ax.plot(x, y)
    ```

5.  Save your figure

    ``` python
    fig.savefig("afghanistan_gdp.png", dpi=300)
    ```

## Complex plots

1.  Extract x and y variables from dataset

    ``` python
    x_year = df[df["country"] == "Afghanistan"]["year"]
    y1 = df[df["country"] == "Afghanistan"]["gdpPercap"]
    y2 = df[df["country"] == "Benin"]["gdpPercap"]
    y3 = df[df["country"] == "Uganda"]["gdpPercap"]
    ```

2.  Create the plot object

    ``` python
    # Change global background back to default
    plt.style.use("default")

    # Create GDP figure
    fig, ax = plt.subplots(figsize=(8,6))

    # Create GDP plot
    ax.plot(x_year, y1, label='Afghanistan', color='darkgreen', linewidth=2, marker='x')
    ax.plot(x_year, y2, label='Benin', color='maroon', linewidth=2, marker='o')
    ax.plot(x_year, y3, label='Uganda', color='blue', linewidth=2, marker='+')

    # Decorate the plot
    ax.legend(fontsize=16, loc='upper center') #automatically uses labels
    ax.set_title("GDP per capita of several countries", fontsize=22, fontweight='bold')
    ax.set_xlabel("Years", fontsize=20, fontweight='bold')
    ax.set_ylabel("GDP per Capita", fontsize=20, fontweight='bold')
    ```

# Fast visualization and theming with Seaborn

Seaborn is a set of high-level pre-sets for Matplotlib.

## Seaborn is a nice way to look at your data

``` python
# Import the Seaborn library
import seaborn as sns

ax = sns.relplot(data=df, x="year", y="lifeExp", hue="country", kind="line", legend=False)
```

## Seaborn makes it easy to use preset styles

Let's make a poster!

1.  Import Iris data set <https://gist.githubusercontent.com/curran/a08a1080b88344b0c8a7/raw/0e7a9b0a5d22642a06d3d5b9bcbad9890c8ee534/iris.csv>

    ``` python
    iris = pd.read_csv("../data/iris.csv")
    iris.head()
    ```

2.  Create a basic scatter plot

    ``` python
    ax = sns.scatterplot(data=iris, x='sepal_length',y='petal_length')
    ```

3.  Change plotting theme

    ``` python
    # plt.style.use("dark_background")

    # Fix grid if necessary
    #plt.rcParams["axes.grid"] = False

    # Make everything visible at a distance
    sns.set_context('poster')

    # Color by species
    ax = sns.scatterplot(data=iris, x='sepal_length', y='petal_length', hue='species',
                         palette='colorblind', size='petal_width')

    # Place legend
    ax.legend(bbox_to_anchor=(2,1))
    ```

    - Read more about `loc` vs. `bbox_to_anchor` in the legend documentation: <https://matplotlib.org/stable/api/legend_api.html>

4.  Learn more about contexts

    ``` python
    help(sns.set_context)
    sns.plotting_context()
    ```

## The Seaborn plot uses Matplotlib under the hood

1.  Tweak labels on graph

    ``` python
    ax.set_xlabel("Sepal Length", fontsize=20, fontweight='bold')
    ax.set_ylabel("Petal Length", fontsize=20, fontweight='bold')
    ```

2.  Set the figure size

    ``` python
    # Set the figure size
    fig = ax.get_figure()
    fig.set_size_inches(8,6)
    ```

3.  Inspect

    ``` python
    fig.figure
    ```

## Box Plots and Swarm Plots

1.  Box plot

    ``` python
    plt.style.use("default")
    ax = sns.boxplot(data=iris, x='species', y='petal_length')
    ```

2.  Swarm plot

    ``` python
    ax = sns.swarmplot(data=iris,x='species', y='petal_length', hue='species', palette='Set1')
    ax.tick_params(axis='x', labelrotation = 45)
    ```

3.  Strip plot

    ``` python
    ax = sns.stripplot(data=iris,x='species', y='petal_length', hue='species', palette='Set1')
    ax.tick_params(axis='x', labelrotation = 45)
    ```

4.  Overlapping plots

    ``` python
    ax = sns.boxplot(data=iris, x='species', y='petal_length', boxprops={"alpha": 0.1})
    sns.stripplot(data=iris, x='species', y='petal_length', ax=ax, palette='Set1', hue='species', alpha=0.5)
    ```

    - The `boxprops` arg allows you to pass Matplotlib parameters to the boxplot function.

## Bar Charts

1.  Bar Plot

    ``` python
    ax = sns.barplot(data=iris, x='species', y='sepal_width')
    ```

    - Default summary statistic is mean, and default error bars are 95% confidence interval.

2.  Add custom parameters

    ``` python
    # Error bars show standard deviation
    ax = sns.barplot(data=iris, x='species', y='sepal_width', errorbar='sd', edgecolor='black')
    ```

3.  (Optional) count plot counts the records in each category

    ``` python
    ax = sns.countplot(data=iris, x='species')
    ```

## Palmer Archipeligo Penguin Data

``` python
penguins = sns.load_dataset("penguins")
penguins
```

## Grouped bar plot

``` python
# Clear previous chart settings
#plt.clf()

sns.set_theme(style="whitegrid")

# Draw a nested barplot by species and sex
fig2 = sns.catplot(
    data=penguins, kind="bar",
    x="species", y="body_mass_g", hue="sex",
    palette="dark", alpha=.6, height=6,
    errorbar='sd'
    #ci='sd'  # This is deprecated in newer versions of Seaborn
)

fig2.despine(left=True)
fig2.set_axis_labels("", "Body mass (g)")
fig2.legend.set_title("")

# Re-display:
#fig2.figure
```

## (Optional) Scatterplot with categorical variables

``` python
plt.clf()
sns.set_theme(style="whitegrid", palette="muted")

# Draw a categorical scatterplot to show each observation
fig3 = sns.swarmplot(data=penguins, x="body_mass_g", y="sex", hue="species")
fig3.set(ylabel="")

#fig3.figure
```

## Multiple linear regression

``` python
plt.clf()
sns.set_theme()

# Plot bill length and bill depth by species
fig4 = sns.lmplot(
    data=penguins,
    x="bill_length_mm", y="bill_depth_mm", hue="species",
    height=5
)

# Use more informative axis labels than are provided by default
fig4.set_axis_labels("Snoot length (mm)", "Snoot depth (mm)")

#fig4.figure
```

## Scatterplot Matrix

``` python
plt.clf()
sns.set_theme(style="ticks")

fig5 = sns.pairplot(penguins, hue="species")

#fig5.figure

# Save our figure
fig5.savefig("scatterplot_matrix.png", dpi=300)
```

## Histograms showing variation within each species

``` python
plt.clf()
sns.set_theme(style="darkgrid")

fig6 = sns.displot(
    penguins, x="bill_length_mm", col="species",
    binwidth=3, height=3, facet_kws=dict(margin_titles=True),
)

#fig6.figure
```

## Joint kernel density estimate

``` python
#
# (i.e. smoothed histograms)
plt.clf()
sns.set_theme(style="ticks")

# Show the joint distribution using kernel density estimation
fig7 = sns.jointplot(
    data=penguins,
    x="bill_length_mm", y="bill_depth_mm", hue="species",
    kind="kde",
)

#fig7.figure
```

## Paired density and scatterplot matrix

``` python
plt.clf()
sns.set_theme(style="white")


fig8 = sns.PairGrid(penguins, diag_sharey=False)
fig8.map_upper(sns.scatterplot, s=15)
fig8.map_lower(sns.kdeplot)
fig8.map_diag(sns.kdeplot, lw=2)

#fig8.figure
```

## (Optional) There are many styling options

1.  Add styling to individual points

    ``` python
    ax = sns.scatterplot(data=iris, x='sepal_length', y='petal_length', hue='species', palette='colorblind', style='species')
    ```

2.  Prettify column names

    ``` python
    words = [' '.join(i) for i in iris.columns.str.split('_')]
    iris.columns = words
    ```

3.  Make a regression plot

    ``` python
    # Color by species, size by petal width
    ax = sns.regplot(data=iris, x='sepal_length', y='petal_length', scatter=True,
                     scatter_kws={'color':'white'})
    ```

## (Optional) Histograms

1.  Histogram of overall data set

    ``` python
    ax = sns.histplot(data=iris, x='petal_length', kde=True)
    ```

    - KDE: If True, compute a kernel density estimate to smooth the distribution and show on the plot as (one or more) line(s).
    - There seems a bimodal distribution of petal length. What factors underly this distribution?

2.  Histogram of data decomposed by category

    ``` python
    ax = sns.histplot(data=iris, x='petal_length', hue='species', palette='Set2')
    ```

3.  Create multiple subplots to compare binning strategies

    ``` python
    # This generates 3 subplots (ncols=3) on the same figure
    fig, axes = plt.subplots(figsize=(12,4), nrows=1, ncols=3)

    # Note that we can use Seaborn to draw on our Matplotlib figure
    sns.histplot(data=iris,x='petal_length', bins=5, ax=axes[0], color='#f5a142')
    sns.histplot(data=iris,x='petal_length', bins=10, ax=axes[1], color='maroon')
    sns.histplot(data=iris,x='petal_length', bins=15, ax=axes[2], color='darkmagenta')
    ```

# Visualization Strategy

## Read the docs

1.  Matplotlib gallery: <https://matplotlib.org/stable/gallery/index.html>
    1.  "Plotting categorical variables" example of multiple subplots
    2.  Download code examples
    3.  .py vs .ipynb
2.  Matplotlib tutorials: <https://matplotlib.org/stable/tutorials/index.html>
3.  Seaborn gallery: <https://seaborn.pydata.org/examples/index.html>
4.  Seaborn tutorials: <https://seaborn.pydata.org/tutorial.html>

## Workflow strategy

1.  Get in the ball park
2.  Look at lots of data
3.  Try lots of presets
4.  Customize judiciously
5.  Build collection of interactive and publication code snippets

# (Optional) How Matplotlib works

## Understanding Matplotlib

1.  Everything is an Artist (object)
2.  Multiple levels of specificity
    - `plt` vs `axes`
    - rcParams vs temporary stylings
3.  Simplified high-level interfaces, aka "syntactic sugar"
    - `legend()` vs get legend handles and patches

## Matplotlib object syntax

- The `object.set_field(value)` usage is taken from Java, which was popular in 2003 when Matplotlib was developing its object-oriented syntax
- You get values back out with `object.get_field(value)`
- The Pythonic way to set a value would be `object.field = value`. However, the Matplotlib getters and setters do a lot of internal bookkeeping, so if you try to set field values directly you will get errors. For example, compare `ax.get_ylabel()` with `ax.yaxis.label`.
- Read "The Lifecycle of a Plot": <https://matplotlib.org/stable/tutorials/introductory/lifecycle.html>
- Read "Why you hate Matplotlib": <https://ryxcommar.com/2020/04/11/why-you-hate-matplotlib/>
