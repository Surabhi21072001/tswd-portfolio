| [home page](./) | [data viz examples](dataviz-examples) | [critique by design](./high-street-coffee-caffeine-redesign.html) | [final project I](./final_project_surabhi.html) | [final project II](final-project-part-two) | [final project III](final-project-part-three) |

# Data Visualization Critique #1

## When Did U.S. States Grant Married Women Property Rights?

For this critique, I evaluated a choropleth map showing the periods in which U.S. states adopted laws granting married women the right to own or control property.

<img src="images/married-womens-property-rights-map.png" alt="Choropleth map of the United States titled 'Year States Adopted Laws Giving Women the Right to Own Property,' with seven colors in a legend running from 1848-1859 to 1940-1959. Maine, New York, Pennsylvania, Wisconsin, Michigan, and Kansas are among the earliest states (1848-1859, teal). Kentucky is the only state in dark green (1890-1899). Texas, Idaho, and Tennessee are olive green (1900-1919), and Florida and Alaska are light blue (1940-1959). The remaining states are gray-brown (1860-1869), blue (1870-1879), or red (1880-1889)." style="max-width: 100%; height: auto; display: block; margin: 1em 0; border: 1px solid #d0d7de; border-radius: 6px;" loading="lazy" />

**Original source:** [National Conference of State Legislatures, “Map Monday: Married Women Granted Right to Control Their Property”](https://www.ncsl.org/resources/map-monday-married-women-granted-right-to-control-their-property#37759)

## Initial Observations

The geographic map is an appropriate format because it allows viewers to compare states and look for regional patterns. State boundaries, a descriptive title, and a legend help establish the subject.

However, the seven colors do not communicate chronological order intuitively. Viewers must repeatedly move between the map and legend to determine which states adopted the laws earlier or later. Several colors are also difficult to distinguish, and the visualization provides only broad date ranges rather than exact state-level adoption years.

Large states such as Texas and California naturally attract more attention because of their geographic size, even though their size does not represent the number of women affected or the historical importance of the legislation.

## Good Charts Evaluation

- **Design execution: +2/10**  

  The geographic format and legend are useful, but the confusing color sequence, similar shades, small text, and limited state-level detail reduce readability.

- **Contextual awareness: +4/10**  

  The map provides historical and geographic context, but it does not clearly explain important regional patterns or why differences in adoption dates matter.

<img src="images/good-charts-matrix.png" alt="The Good Charts Matrix, a grid with Design execution on the horizontal axis and Contextual awareness on the vertical axis, both running from -10 to 10. A cat cutout marks this critique's placement at about 2 on design execution and 4 on contextual awareness, in the upper-right quadrant." style="max-width: 100%; height: auto; display: block; margin: 1em 0; border: 1px solid #d0d7de; border-radius: 6px;" loading="lazy" />

*Placement of the original map on the Good Charts Matrix: design execution +2, contextual awareness +4.*

## Three Recommended Improvements

### 1. Use a chronological, accessible color scale

Replace the seven unrelated colors with a seven-step Viridis palette. Earlier adoption periods would use lighter yellow-green shades, while later periods would use progressively darker blue-purple shades.

Arrange the legend chronologically from 1848–1859 through 1940–1959 and test adjacent colors for accessibility. This would help viewers understand the timeline without repeatedly consulting the legend.

### 2. Strengthen the title and typography

Change the title to:

> **When Did U.S. States Grant Married Women Property Rights?**

Place it above the map using a stronger visual hierarchy. Use a readable typeface and consistent sizing for the title, legend, and supporting labels.

### 3. Provide precise state-level information

Add state abbreviations wherever they remain readable and include a supplementary table containing each state and its exact adoption year. Sort the table chronologically so readers can identify early and late adopters without overcrowding the map.

For an interactive version, state names and exact adoption years could instead appear in tooltips.

## Reflection

I relied on a combination of my own observations and Microsoft Copilot’s feedback. My initial review identified problems with the color scheme, readability, and lack of precise state-level information.

Copilot helped me recognize that seven shades of a single color could create accessibility problems and that interactive tooltips would not be suitable for a static visualization. I retained my original critique while refining the recommendations to make them more practical and accessible.

This exercise showed me that AI is most useful as a critical reviewer rather than as a replacement for design judgment. Its feedback helped expose limitations I had initially overlooked, but I still had to decide which suggestions were appropriate for the visualization.

## AI Acknowledgment

I used Microsoft Copilot, as required by the assignment, to critique my three initial design recommendations and suggest possible improvements.

## Reference

Berinato, S. (2016). *Good Charts: The HBR Guide to Making Smarter, More Persuasive Data Visualizations.*

[Return to Portfolio](./)
