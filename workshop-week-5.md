| [home page](./) | [data viz examples](dataviz-examples) | [critique by design](./high-street-coffee-caffeine-redesign.html) | [final project I](./final_project_surabhi.html) | [final project II](final-project-part-two) | [final project III](final-project-part-three) |

# Practicing Persuasion

For this exercise, I redesigned a misleading stock chart comparing Elan Inc. and Pomme Co. The original visualization appeared to show Elan overtaking Pomme, even though Pomme’s share price remained substantially higher.

## Problems with the Original

The original visualization could mislead viewers because:

- It used different vertical-axis ranges for the two companies.
- The unequal scales made the lines appear to cross.
- It used a logarithmic scale that was not clearly explained.
- Its title, “Elan Inc. Overtakes Pomme Co.,” reinforced an inaccurate interpretation.

I redesigned the chart in two ways to demonstrate how the same data can support different, but still responsible, stories.

## 1. Comparing Actual Share Prices

<img src="images/Share%20Prices_%20Pomme%20Remains%20Higher-2.png" alt="Line chart titled 'Share Prices: Pomme Remains Higher' with the subtitle 'A single scale shows the actual difference in share value.' Both companies are plotted on one dollar scale from $0 to $800, from November 2012 to September 2013. Pomme's share price falls from roughly $650 to roughly $400 by mid-2013 and recovers to about $500. Elan's rises slowly from roughly $30 to roughly $165. Pomme stays well above Elan throughout." style="max-width: 100%; height: auto; display: block; margin: 1em 0; border: 1px solid #d0d7de; border-radius: 6px;" loading="lazy" />

The first redesign places both companies’ share prices on the same linear scale. This provides a fair comparison and clearly shows that Pomme’s share price remained considerably higher than Elan’s throughout the period.

## 2. Comparing Investment Growth

<img src="images/Elan%20Delivers%20Stronger%20Growth-1.png" alt="Line chart titled 'Elan Delivers Stronger Growth' showing the percentage change in stock price since Sept. 17, 2012, on a scale from -100% to 400% with a black zero line. Elan rises to roughly 400% by September 2013, while Pomme drifts down to about -40%. A caption reads 'Elan gained substantially while Pomme declined.'" style="max-width: 100%; height: auto; display: block; margin: 1em 0; border: 1px solid #d0d7de; border-radius: 6px;" loading="lazy" />

Share price alone does not necessarily reveal which company was the stronger investment. Therefore, the second redesign compares each stock’s percentage change from the same starting point.

This version shows that Elan experienced substantial growth while Pomme declined. It makes a persuasive case for Elan as the stronger investment without claiming that its share price became higher than Pomme’s.

## Takeaway

The same dataset can communicate different stories depending on the scale, reference point, and metric selected. The first visualization communicates the actual difference in share prices, while the second focuses on investment performance.

This exercise showed me that persuasion in data visualization does not require misleading the audience. A chart can emphasize a particular argument while remaining transparent about what is being measured.

**Source:** Scott Berinato, *Good Charts Workbook* (2019), Chapter 4, p. 149. Values are approximate readings from the original visualization.

**AI disclosure:** ChatGPT assisted with creating the digital visualizations.

[Return to Portfolio](./)
