| [home page](https://surabhi21072001.github.io/tswd-portfolio/) | [data viz examples](dataviz-examples) | [critique by design](critique-by-design) | [final project I](final-project-part-one) | [final project II](final-project-part-two) | [final project III](final-project-part-three) |

# Wireframes / storyboards

The initial storyboard followed a simple comparison structure: introduce the five U.S. gateways, compare their service from India, examine their onward service to Pittsburgh, and identify the strongest overall option. Following instructor feedback, I revised the structure to focus more specifically on CMU/Heinz students and the seasonal nature of their travel decisions.

The final story progresses from the overall India-service comparison to the route network, the balance between the two legs of the journey, and a monthly explorer connected to the Heinz academic calendar. The final Shorthand implementation and the individual D3 visualizations linked below represent the high-fidelity versions of these concepts.

<div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(280px, 1fr)); gap: 1.2em; margin: 1.2em 0;">
<figure style="margin: 0;">
  <img src="images/final-project/india-service-gateway-comparison.png" alt="Donut chart titled 'How is India service distributed across the five gateways?' showing 2,899 scheduled departures: New York-JFK 1,028 (35.5%), San Francisco 804 (27.7%), Newark 727 (25.1%), Chicago-O'Hare 231 (8.0%), and Washington-Dulles 109 (3.8%)." style="width: 100%; height: auto; display: block; border: 1px solid #d0d7de; border-radius: 6px;" loading="lazy" />
  <figcaption style="font-size: 0.9em; margin-top: 0.4em;">India-service comparison showing the relative volume of flights received by each gateway.</figcaption>
</figure>
<figure style="margin: 0;">
  <img src="images/final-project/route-flow-map.png" alt="Map of the United States with curved routes from San Francisco, Chicago-O'Hare, Newark, New York-JFK, and Washington-Dulles to Pittsburgh. Line thickness shows departures, and a ranked list places Chicago-O'Hare first with 3,690 departures." style="width: 100%; height: auto; display: block; border: 1px solid #d0d7de; border-radius: 6px;" loading="lazy" />
  <figcaption style="font-size: 0.9em; margin-top: 0.4em;">Route-flow concept showing onward connections from the five gateways to Pittsburgh.</figcaption>
</figure>
<figure style="margin: 0;">
  <img src="images/final-project/connected-dot-gateway-balance.png" alt="Connected-dot chart titled 'Which gateway offers the strongest balance?' showing India service and Pittsburgh service scores from 0 to 100 for each gateway, with Newark scoring 71 and 61 and highlighted as having the strongest balance." style="width: 100%; height: auto; display: block; border: 1px solid #d0d7de; border-radius: 6px;" loading="lazy" />
  <figcaption style="font-size: 0.9em; margin-top: 0.4em;">Revised connected-dot comparison showing the balance between India service and onward Pittsburgh service.</figcaption>
</figure>
<figure style="margin: 0;">
  <img src="images/final-project/monthly-gateway-explorer.png" alt="Bar chart titled 'Which gateway is strongest during your CMU travel month?' for August, labeled Fall arrival, showing New York-JFK at 84 departures, San Francisco 64, Newark 62, Chicago-O'Hare 18, and Washington-Dulles 14." style="width: 100%; height: auto; display: block; border: 1px solid #d0d7de; border-radius: 6px;" loading="lazy" />
  <figcaption style="font-size: 0.9em; margin-top: 0.4em;">Monthly gateway explorer incorporating Heinz College academic-calendar periods.</figcaption>
</figure>
</div>

<p><a href="https://carnegiemellon.shorthandstories.com/which-u-s-gateway-best-connects-india-to-pittsburgh/index.html" target="_blank" rel="noopener noreferrer"><strong>Read the published Shorthand story</strong></a></p>

# User research

## Research goal

The research evaluated whether CMU/Heinz students could:

- Understand the gateway comparisons.
- Use the interactive visualizations.
- Identify why Newark represents the strongest balance.
- Use seasonal and academic-calendar information when planning travel.
- Identify information that was confusing or missing.

## Target audience

The story is written for:

- Current or incoming CMU/Heinz students.
- Students who travel between India and Pittsburgh.
- People who have planned or completed an international trip involving a U.S. connection.

## Participant recruitment

I selected three representative participants who span different levels of familiarity with India–Pittsburgh travel, from an experienced traveler to someone new to U.S. gateway options. To protect privacy, they are described only in broad terms, and this page contains no names, contact details, or itineraries.

- **Participant A:** CMU graduate student in their 20s who has traveled between India and Pittsburgh.
- **Participant B:** International student in their 20s who has planned connecting travel through a U.S. gateway.
- **Participant C:** CMU student in their 20s who is less familiar with U.S. gateway options.

Participants were recruited from my CMU student network based on their familiarity with international travel or U.S. connecting airports. Before each interview, I explained the purpose of the research and received their agreement to include anonymous, paraphrased findings. No names, contact details, or exact itineraries are included.

## Interview protocol

Each interview lasted approximately 15–20 minutes. Participants reviewed the story and completed a few interpretation tasks. I then asked follow-up questions about clarity, usefulness, interaction, and missing information.

### Interview script

1. How do you normally decide which U.S. airport to connect through?
2. What factors matter most: frequency, travel time, reliability, cost, or ease of connection?
3. Does the story clearly explain what is being compared?
4. What do you think "strongest balance" means in this story?
5. Based on the visualization, which gateway would you select and why?
6. Is it clear why Newark is the recommended balanced option?
7. Can you use the monthly or seasonal controls without additional instructions?
8. Is the CMU/Heinz academic-calendar context useful?
9. Which visualization was easiest and most difficult to understand?
10. What information is missing?
11. What is the single most important change you would make?

## Research findings

### Instructor and design-critique feedback

<div style="border-left: 6px solid #2563eb; background: #eff6ff; padding: 0.6em 1em; margin: 1em 0;" markdown="1">

**Source: instructor and design-critique feedback.** This is separate from the participant interviews below.

</div>

The feedback I received:

- The project should be made more specific to CMU students.
- Seasonal differences may make certain gateways more useful at different times.
- Additional datasets could help complete the story.
- The project could work as an exploratory tool that lets users compare gateway options.
- The "Which gateway offers the strongest balance?" section needed to be more interpretive.
- The story needed to explain more explicitly why Newark was recommended.
- User research documentation should be placed on the GitHub portfolio page.

### Participant interview findings

Findings from the three interviews. Participants are anonymous.

Interview responses were recorded as notes rather than verbatim transcripts; therefore, the comments below are presented as paraphrases rather than direct quotations.

#### Participant A

- **Background:** CMU graduate student in their 20s who frequently travels between India and Pittsburgh.
- **Key observation:** Understood the gateway comparison but initially assumed the airport with the most flights from India would automatically be the best option.
- **Useful element:** The route-flow map made the onward Pittsburgh connection easy to compare.
- **Confusing or missing:** Wanted a clearer explanation of how the two flight-service measures were balanced.
- **Comment (paraphrased):** JFK looks strongest at first, but the Pittsburgh connection changes the decision.

#### Participant B

- **Background:** International graduate student in their 20s who has experience planning travel through a U.S. gateway.
- **Key observation:** Participant B understood the two flight-service measures individually but found the original balance visualization difficult to interpret. The participant wanted the recommendation to be communicated more directly.
- **Useful element:** The route-flow map helped the participant understand the onward Pittsburgh connection.
- **Confusing or missing:** The original visualization did not clearly show how the two measures contributed to the overall recommendation.
- **Response:** Based on this feedback, I subsequently redesigned the balance graph as an interactive connected-dot plot, added clearer labels and annotations, and explicitly explained why Newark offers the strongest balance. This redesign was my own response to the feedback.
- **Comment (paraphrased):** The original comparison needed a more direct explanation of how the two measures supported the Newark recommendation.

#### Participant C

- **Background:** CMU student in their 20s with limited experience planning travel between India and Pittsburgh.
- **Key observation:** Participant C considered airfare an important factor when selecting a gateway and wanted fare information included alongside flight frequency.
- **Useful element:** The gateway comparisons helped narrow the available connection options before considering price.
- **Confusing or missing:** The story did not include comparable airfare information for each gateway.
- **Response:** Fare data was not added because prices vary by travel date, booking date, airline, baggage rules, and itinerary. Obtaining a consistent and defensible fare dataset for all five gateways was outside the scope of this project.
- **Comment (paraphrased):** Fare information would make the tool more useful when making a final booking decision.

### Responses by question

<div style="overflow-x: auto;" markdown="1">

| Question | Participant A | Participant B | Participant C |
|----------|---------------|---------------|---------------|
| 1. How they choose a connecting airport | Schedule and total journey time | Connection reliability and onward service | Fare, followed by total travel time and connection simplicity |
| 2. Factors that matter most | Travel time and frequency | Onward frequency and connection simplicity | Fare, itinerary duration, and ease of connection |
| 3. Clarity of the comparison | Mostly clear | Individual measures were clear, but their relationship was initially difficult to interpret | The flight-service comparison was clear, but it did not represent price |
| 4. What "strongest balance" means | Strong service from India and to Pittsburgh | A gateway that performs well on both parts of the journey | A practical compromise between India service and Pittsburgh service |
| 5. Which gateway they would select | Newark | Newark | Newark appeared balanced, but fares would be compared before booking |
| 6. Is Newark's recommendation clear? | Yes, after the interpretive annotation | Needed a more direct explanation of how the two measures supported the recommendation | Clear based on flight frequency, although price was not represented |
| 7. Monthly or seasonal controls | Used unaided | Could use the control without assistance | Used after a short instruction |
| 8. Is the academic-calendar context useful? | Very useful | Useful for planning travel around university breaks | Helpful, but secondary to fare |
| 9. Easiest and most difficult visualization | Route map easiest; connected-dot plot hardest | Route-flow map easiest; original balance graph most difficult | Route map easiest; making a final choice without fare data most difficult |
| 10. Missing information | Total itinerary duration | Clearer explanation of the relationship between the two measures | Comparable airfare information |
| 11. Most important change | Explain how the balance between the two flight-service measures is assessed. | Redesign and annotate the balance visualization | Add fare information if a reliable and consistent dataset becomes available |
{: style="min-width: 760px;"}

</div>

### Cross-participant themes

- Onward Pittsburgh service affected how participants evaluated the gateways; India flight volume alone was not sufficient for making the decision.
- The research showed the importance of explaining how the two flight-service measures relate to the final recommendation.
- Seasonal and CMU-calendar context made the comparison more relevant to student travel planning.
- Practical booking factors such as fare, duration, and reliability were requested, but should only be added using consistent and defensible data.

### What participants found useful, and what was confusing

- **Useful:** Participant A found the route-flow map helpful for understanding the onward Pittsburgh connection. Participant B found the route-flow map useful and identified the need for a clearer balance comparison. Participant C found the gateway comparisons useful for narrowing the options before considering price.
- **Confusing or missing:** Participant A wanted a clearer explanation of how the two measures were balanced. Participant B found the original balance visualization difficult to interpret. Participant C wanted comparable fare information.

## Changes made in response

Changes are separated into those that respond to instructor feedback and those suggested by the participant interviews.

### Changes responding to instructor feedback

<div style="overflow-x: auto;" markdown="1">

| Instructor feedback | Design decision | Change implemented |
|---------------------|-----------------|--------------------|
| The project should be made more specific to CMU students | Frame the comparison around the CMU/Heinz student experience | Added CMU/Heinz academic-calendar and seasonal framing. The gateway explorer marks Heinz College 2026–27 academic periods. |
| Seasonal differences may make certain gateways more useful at different times. The project could work as an exploratory tool. | Let readers compare gateways for the month they travel | Added an interactive monthly gateway explorer. |
| The "strongest balance" section needed to be more interpretive, and the story needed to explain more explicitly why Newark was recommended | Explain the reasoning instead of only showing the chart | Added a clearer explanation of why Newark provides the strongest balance. The story explains that Newark does not rank first on either individual leg. |
| Additional datasets could help complete the story | Add fare, duration, or reliability data only from consistent, defensible sources | Not implemented. Listed under next steps. |
| User research documentation should be placed on the GitHub portfolio page | Document the research here | This page. |
{: style="min-width: 640px;"}

</div>

### Other implemented changes

<div style="overflow-x: auto;" markdown="1">

| Change implemented | Linked feedback |
|--------------------|-----------------|
| Added an interactive connected-dot comparison and route-flow map | Participant B's difficulty interpreting the original balance comparison, together with instructor feedback requesting a more interpretive and explicit explanation |
| Improved text readability and image attribution | My own design review after testing the story on desktop and mobile |

</div>

### What the participant interviews suggest

<div style="overflow-x: auto;" markdown="1">

| Participant feedback | What it suggests | Status |
|----------------------|------------------|--------|
| Participant B found the original balance comparison difficult to interpret and wanted the Newark recommendation explained more directly | Redesign the comparison and explain how India service and onward Pittsburgh service contribute to the recommendation | Implemented. I replaced the original graph with an interactive connected-dot comparison and added an explicit explanation of why Newark offers the strongest balance. |
| Participant C wanted airfare information included in the gateway comparison | Add comparable fare information if a consistent and defensible dataset can be obtained | Future work. Not implemented, because fares are highly dynamic and obtaining a reliable route-level dataset was outside the scope of this project. |
| Participant A wanted a clearer explanation of how the two flight-service measures were balanced | Explain the relationship between the two legs in plain language | Implemented. I strengthened the interpretive text accompanying the gateway-balance comparison. |
{: style="min-width: 640px;"}

</div>

## Limitations and next steps

- The research used a small sample of three participants, so the findings should be treated as directional rather than conclusive.
- Future research could test the story with a larger and more diverse group of CMU students.
- Comparable fare data could strengthen the decision tool, but fares vary by booking date, travel date, airline, baggage rules, and itinerary.
- Fare information should only be incorporated if a consistent, reproducible, and defensible dataset becomes available.
- Itinerary duration and reliability could also be explored if appropriate data sources become available.

## Final project links

> **Published story:** <a href="https://carnegiemellon.shorthandstories.com/which-u-s-gateway-best-connects-india-to-pittsburgh/index.html" target="_blank" rel="noopener noreferrer"><strong>Which U.S. Gateway Best Connects India to Pittsburgh?</strong></a>

The interactive D3 visualizations used in the story, each hosted in this portfolio:

- <a href="d3_india_donut/" target="_blank" rel="noopener noreferrer">India service by gateway (interactive donut)</a>
- <a href="d3_pittsburgh_routes/" target="_blank" rel="noopener noreferrer">Gateway routes to Pittsburgh (interactive map)</a>
- <a href="d3_balance_explorer/" target="_blank" rel="noopener noreferrer">Gateway balance (connected dot plot)</a>
- <a href="d3_gateway_explorer/" target="_blank" rel="noopener noreferrer">CMU gateway explorer (India service by month)</a>

## References

- U.S. Department of Transportation, Bureau of Transportation Statistics. *T-100 Segment (All Carriers), 2025.* Source of the India-to-gateway and gateway-to-Pittsburgh flight counts. Accessed November 18, 2026. <a href="https://transtats.bts.gov/Fields.asp?QO_fu146_anzr=Nv4+Pn44vr45&amp;gnoyr_VQ=FMG" target="_blank" rel="noopener noreferrer">https://transtats.bts.gov/Fields.asp?QO_fu146_anzr=Nv4+Pn44vr45&amp;gnoyr_VQ=FMG</a>
- Carnegie Mellon University, Heinz College. *2026–27 academic calendar.* Supplied the academic periods used in the monthly gateway explorer.
- us-atlas (version 3). *states-10m.json*, U.S. state boundary map data used in the Pittsburgh route map, served by jsDelivr. <a href="https://cdn.jsdelivr.net/npm/us-atlas@3/states-10m.json" target="_blank" rel="noopener noreferrer">https://cdn.jsdelivr.net/npm/us-atlas@3/states-10m.json</a>
- D3.js (version 7) and topojson-client (version 3), JavaScript libraries used to build the visualizations, loaded from jsDelivr. <a href="https://cdn.jsdelivr.net/npm/d3@7" target="_blank" rel="noopener noreferrer">https://cdn.jsdelivr.net/npm/d3@7</a>; <a href="https://cdn.jsdelivr.net/npm/topojson-client@3" target="_blank" rel="noopener noreferrer">https://cdn.jsdelivr.net/npm/topojson-client@3</a>
- Image credits for the Shorthand story: airplane-wing photograph, <a href="https://www.pexels.com/photo/6105983/" target="_blank" rel="noopener noreferrer">Pexels photo 6105983</a>; map photograph by Nejc Soklič, <a href="https://unsplash.com/photos/a-map-of-the-world-with-a-plane-flying-over-it-xO4k5GJI-Kw" target="_blank" rel="noopener noreferrer">Unsplash</a>; airport-terminal photograph, <a href="https://www.pexels.com/photo/39342503/" target="_blank" rel="noopener noreferrer">Pexels photo 39342503</a>.

## AI acknowledgements

AI tools (ChatGPT) were used to help organize and edit anonymized interview notes, revise explanatory text, troubleshoot portions of the D3 implementation, and identify usability improvements. I reviewed and revised the generated material, verified the visualization behavior and links, and remained responsible for the research findings, analysis, design decisions, and final submission.
