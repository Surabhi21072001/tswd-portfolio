| [home page](./) | [data viz examples](dataviz-examples) | [critique by design](./high-street-coffee-caffeine-redesign.html) | [final project I](./final_project_surabhi.html) | [final project II](final-project-part-two) | [final project III](final-project-part-three) |

# Final Project Part III

## Final project

This project examines which of five U.S. gateways—New York–JFK, Newark, Chicago–O’Hare, San Francisco and Washington–Dulles—offers the strongest connection for a journey from India to Pittsburgh. Rather than evaluating only the international flight, the story compares both parts of the journey: India to the U.S. gateway and the gateway to Pittsburgh.

<div style="border-left: 6px solid #c41230; background: #fdf2f4; padding: 1em 1.2em; margin: 1.2em 0; text-align: center;">
  <p style="margin: 0 0 0.8em 0;"><strong>Which U.S. Gateway Best Connects India to Pittsburgh?</strong><br>The published interactive data story</p>
  <a href="https://carnegiemellon.shorthandstories.com/which-u-s-gateway-best-connects-india-to-pittsburgh/index.html" target="_blank" rel="noopener noreferrer" style="display: inline-block; padding: 0.7em 1.6em; background: #c41230; color: #ffffff; border-radius: 6px; font-weight: 600; text-decoration: none;">Read the published story</a>
</div>

This page is the behind-the-scenes account of that story. It explains the audience, the changes made after Part II, the design and method, the limits of the data, and what I learned.

<div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(230px, 1fr)); gap: 0.8em; margin: 1em 0;">
<a href="https://github.com/Surabhi21072001/tswd-portfolio" target="_blank" rel="noopener noreferrer" style="display: block; padding: 0.8em 1em; border: 1px solid #d0d7de; border-radius: 6px; text-decoration: none;"><strong>GitHub repository</strong><br><span style="font-size: 0.9em; color: #57606a;">Source for this portfolio and the four D3 pages</span></a>
<a href="./final_project_surabhi.html" style="display: block; padding: 0.8em 1em; border: 1px solid #d0d7de; border-radius: 6px; text-decoration: none;"><strong>Part I</strong><br><span style="font-size: 0.9em; color: #57606a;">Outline, data plan, and Tableau prototypes</span></a>
<a href="./final-project-part-two.html" style="display: block; padding: 0.8em 1em; border: 1px solid #d0d7de; border-radius: 6px; text-decoration: none;"><strong>Part II</strong><br><span style="font-size: 0.9em; color: #57606a;">User research protocol and findings</span></a>
<a href="./final-project-part-three.html" style="display: block; padding: 0.8em 1em; border: 1px solid #d0d7de; border-radius: 6px; text-decoration: none;"><strong>Part III (this page)</strong><br><span style="font-size: 0.9em; color: #57606a;">Behind-the-scenes writeup and reflection</span></a>
<a href="d3_india_donut/" style="display: block; padding: 0.8em 1em; border: 1px solid #d0d7de; border-radius: 6px; text-decoration: none;"><strong>India-service donut</strong><br><span style="font-size: 0.9em; color: #57606a;">How India service is distributed across the five gateways</span></a>
<a href="d3_pittsburgh_routes/" style="display: block; padding: 0.8em 1em; border: 1px solid #d0d7de; border-radius: 6px; text-decoration: none;"><strong>Pittsburgh route-flow map</strong><br><span style="font-size: 0.9em; color: #57606a;">Onward service from each gateway to Pittsburgh</span></a>
<a href="d3_balance_explorer/" style="display: block; padding: 0.8em 1em; border: 1px solid #d0d7de; border-radius: 6px; text-decoration: none;"><strong>Gateway-balance connected-dot plot</strong><br><span style="font-size: 0.9em; color: #57606a;">Both legs of the journey on one 0–100 scale</span></a>
<a href="d3_gateway_explorer/" style="display: block; padding: 0.8em 1em; border: 1px solid #d0d7de; border-radius: 6px; text-decoration: none;"><strong>CMU monthly gateway explorer</strong><br><span style="font-size: 0.9em; color: #57606a;">India service by month, with academic-calendar notes</span></a>
</div>

## Intended audience

The primary audience is current and incoming CMU/Heinz students traveling from India to Pittsburgh. Pittsburgh has no nonstop passenger service from India, so these students cannot simply choose the airport with the most direct flights. They must evaluate a U.S. gateway and the onward connection from that gateway to Pittsburgh.

This audience needs a clear, nontechnical comparison. The central idea they need to understand is that the gateway with the most service from India may not provide the strongest complete journey. CMU academic periods, such as the arrival for fall classes and the departure for winter break, make monthly variation especially relevant, because a gateway that is strong in one month may be weaker in another. The story is intended as a data-informed starting point for planning, not a booking engine.

The audience shaped several choices. In the vocabulary, the charts use plain labels such as “India service” and “Pittsburgh service” rather than statistical terms. In the story structure, the opening scenario is a student returning to Pittsburgh for the start of the fall semester, and the story then builds from the first flight to the onward connection. In the chart annotations, the donut, the route map and the balance plot each carry a short plain-language takeaway, such as which gateway received the largest share of India service or which gateway ranks first for Pittsburgh. The monthly explorer lets a reader choose a travel month and shows a note when that month matches a CMU travel period, such as fall arrival. The final call to action gives a student three concrete steps to take before booking.

## How the project changed after Part II

After Part II, the main change was to make the project more specific to its audience. My instructor’s feedback was that the project should be more specific to CMU students and that seasonal differences might make certain gateways more useful at different times. In response, I clarified that the story is written for CMU and Heinz students, and I framed it around a student travel-planning decision: returning to Pittsburgh for the beginning of the fall semester. That scenario was my own design decision, made in the same direction as the instructor’s feedback. It made the analysis less abstract by tying it to a decision a student might actually face.

I also made the structure of the analysis more explicit. The journey is presented as two analytical legs: the first from India to a U.S. gateway, and the second from that gateway to Pittsburgh. The instructor also said that the “strongest balance” section needed to be more interpretive and that the story needed to explain more explicitly why Newark was recommended. One participant in my user research, Participant B in Part II, similarly found the original balance comparison difficult to interpret. In response, I clarified the definition of balanced strength, added direct comparisons among JFK, Chicago–O’Hare and Newark, and made the interpretation more prominent below the visualization. I also replaced the original balance graph with an interactive connected-dot plot, a change documented in Part II as responding to both Participant B’s feedback and the instructor’s request for a more interpretive explanation.

I connected the monthly gateway explorer to CMU/Heinz travel periods, following the instructor’s suggestion that the project work as an exploratory tool and that seasonality matters. I added a final call to action that turns the findings into three steps: choose the travel month, compare the onward Pittsburgh connection, and verify the complete live itinerary before booking. That call to action was my own design decision. I also improved text readability over background imagery, which came from my own design review after testing the story on desktop and mobile, and I completed the data citations, image credits and AI acknowledgment.

<div style="overflow-x: auto;" markdown="1">

| Change after Part II | Source of the change |
|----------------------|----------------------|
| Clarified the audience as CMU and Heinz students; added CMU/Heinz seasonal framing | Instructor feedback |
| Added the monthly gateway explorer and connected it to CMU travel periods | Instructor feedback |
| Added the student scenario of returning for the fall semester | My own design decision, in the direction of the instructor’s feedback |
| Presented the journey as two explicit analytical legs | My own design decision |
| Strengthened the explanation of why Newark has the strongest balance; added direct comparisons with JFK and Chicago–O’Hare | Instructor feedback and Participant B’s feedback |
| Added the interactive connected-dot plot and the route-flow map | Participant B’s feedback and instructor feedback, as documented in Part II |
| Added the final three-step call to action | My own design decision |
| Improved text readability over background imagery | My own design review |
| Added or completed data citations, image credits and the AI acknowledgment | Completion of the final deliverable |
{: style="min-width: 560px;"}

</div>

## User research and audience feedback

I summarize the research here; the complete protocol, interview script and findings are in [Part II](./final-project-part-two.html).

Three anonymized participants took part. The research examined whether readers understood the gateway comparison, the idea of “strongest balance,” the interactive controls and the CMU-specific context. Participants A and B both needed a clearer interpretation of how the two measures related to the balance recommendation. Participants also named factors they would like a decision tool to include: Participant C wanted fare information, Participant A wanted total itinerary duration, and Participant B said connection reliability guides how they choose an airport. These factors could not be added consistently, so I treated them as future work. Interview responses were recorded as notes rather than verbatim transcripts, so Part II presents them as paraphrases and not as direct quotations.

## Story and design decisions

The story follows a visual sequence, and each visualization was chosen for a specific job:

1. **Interactive donut.** It introduces the distribution of India service. A donut suits a high-level composition comparison across five gateways.
2. **Route-flow map.** It shows onward gateway-to-Pittsburgh service. A map shows the geographic relationship, and line thickness shows route frequency.
3. **Connected-dot (dumbbell) chart.** It compares the two legs on a common scale. It shows two values per gateway and the gap between them, so strength and imbalance appear at once.
4. **Monthly bar-chart explorer.** It connects seasonality to CMU travel periods. Once a reader selects a month, bars make ranking and comparison easy.
5. **Gateway trade-off cards.** They summarize each gateway’s strengths and weaknesses in the published story.
6. **Final checklist.** It turns the findings into an actionable method.

<div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(280px, 1fr)); gap: 1.2em; margin: 1.2em 0;">
<figure style="margin: 0;">
  <a href="d3_india_donut/"><img src="images/final-project/india-service-gateway-comparison.png" alt="Donut chart of 2,899 India departures across the five gateways: New York-JFK 35.5%, San Francisco 27.7%, Newark 25.1%, Chicago-O'Hare 8.0%, Washington-Dulles 3.8%." style="width: 100%; height: auto; display: block; border: 1px solid #d0d7de; border-radius: 6px;" loading="lazy" /></a>
  <figcaption style="font-size: 0.9em; margin-top: 0.4em;">1. India-service donut (opens the interactive version).</figcaption>
</figure>
<figure style="margin: 0;">
  <a href="d3_pittsburgh_routes/"><img src="images/final-project/route-flow-map.png" alt="Map of the United States with routes from the five gateways to Pittsburgh. Chicago-O'Hare ranks first with 3,690 departures." style="width: 100%; height: auto; display: block; border: 1px solid #d0d7de; border-radius: 6px;" loading="lazy" /></a>
  <figcaption style="font-size: 0.9em; margin-top: 0.4em;">2. Pittsburgh route-flow map (opens the interactive version).</figcaption>
</figure>
<figure style="margin: 0;">
  <a href="d3_balance_explorer/"><img src="images/final-project/connected-dot-gateway-balance.png" alt="Connected-dot chart of India service and Pittsburgh service scores for each gateway on a 0 to 100 scale, with Newark highlighted as having the strongest balance." style="width: 100%; height: auto; display: block; border: 1px solid #d0d7de; border-radius: 6px;" loading="lazy" /></a>
  <figcaption style="font-size: 0.9em; margin-top: 0.4em;">3. Connected-dot gateway-balance plot (opens the interactive version).</figcaption>
</figure>
<figure style="margin: 0;">
  <a href="d3_gateway_explorer/"><img src="images/final-project/monthly-gateway-explorer.png" alt="Bar chart of August India departures by gateway, labeled Fall arrival, with New York-JFK highest at 84." style="width: 100%; height: auto; display: block; border: 1px solid #d0d7de; border-radius: 6px;" loading="lazy" /></a>
  <figcaption style="font-size: 0.9em; margin-top: 0.4em;">4. Monthly gateway explorer (opens the interactive version).</figcaption>
</figure>
</div>

**Color.** I used color to support comparison rather than decoration. In the connected-dot plot, red marks India service and blue marks Pittsburgh service, so the two legs remain distinguishable for every gateway. The route-flow map draws routes in blue and marks Pittsburgh in red. The monthly explorer draws bars in blue and highlights the leading gateway for the selected month in red. The donut gives each gateway its own color. I have not tested the palette for accessibility compliance, so I make no accessibility claim here.

## Data and analytical method

The primary source is the U.S. Department of Transportation, Bureau of Transportation Statistics, T-100 Segment (All Carriers), 2025. The analysis uses performed scheduled passenger departures from the segment data, as described in [Part I](./final_project_surabhi.html).

- India-to-gateway departures were aggregated for the five selected gateways.
- Gateway-to-Pittsburgh departures were aggregated separately.
- Monthly India-to-gateway departures were used for the seasonal explorer.
- Academic-calendar notes were added to the monthly explorer as contextual annotations, attributed there to the Heinz College 2026–27 calendar.

The connected-dot chart converts each leg to a score out of 100:

- **India service score** = (gateway’s India departures ÷ highest India-departure total) × 100
- **Pittsburgh service score** = (gateway’s Pittsburgh departures ÷ highest Pittsburgh-departure total) × 100
- **Balanced strength** = the lower of the two normalized scores

<div style="overflow-x: auto;" markdown="1">

| Gateway | India departures | Pittsburgh departures | India score | Pittsburgh score | Balanced strength (weaker leg) |
|---------|------------------|-----------------------|-------------|------------------|--------------------------------|
| Newark | 727 | 2,269 | 71 | 61 | **61** |
| New York–JFK | 1,028 | 2,047 | 100 | 55 | 55 |
| Chicago–O’Hare | 231 | 3,690 | 22 | 100 | 22 |
| San Francisco | 804 | 580 | 78 | 16 | 16 |
| Washington–Dulles | 109 | 1,479 | 11 | 40 | 11 |
{: style="min-width: 560px;"}

</div>

Newark’s weaker-leg score is 61 out of 100, higher than the weaker leg of the other four gateways in this comparison. Balanced strength is not a universal measure of the “best airport.” It is a project-specific method for identifying a gateway that has no comparatively weak leg.

## Key finding

<div style="border-left: 6px solid #c41230; background: #fdf2f4; padding: 1em 1.2em; margin: 1.2em 0;" markdown="1">

**JFK leads in service from India, while Chicago–O’Hare leads in service to Pittsburgh. Newark does not lead either measure, but it performs strongly on both. Based on the project’s weaker-leg method, Newark offers the strongest balanced starting point among the five selected gateways.**

</div>

The appropriate booking may still depend on origin airport, fare, total duration, layover feasibility, baggage rules and current schedules.

## Final call to action

1. Choose the CMU travel month and identify gateways with strong India service.
2. Compare the onward connection from the gateway to Pittsburgh.
3. Verify the complete live itinerary, including fare, duration, layover and baggage requirements.

> **Compare the complete journey—not only the flight that brings you into the United States.**

## Limitations and future work

The T-100 data records aggregated flight segments rather than complete passenger itineraries. The analysis therefore cannot establish that passengers arriving from India continued to Pittsburgh. It does not measure fares, complete itinerary duration, immigration waits, terminal changes, baggage transfers, reliability or missed connections. I excluded fares because a consistent and defensible dataset was not available for all five gateways. The comparison covers only five selected gateways.

Future work could include:

- Origin-airport selection within India
- Reliable fare data
- Complete itinerary duration
- Connection feasibility
- Delay and cancellation reliability
- Additional gateways
- Personalized weighting of cost, duration, frequency and reliability
- Additional testing with CMU students

## Reflection and lessons learned

Defining the audience changed the project. It began as a general comparison of airports and became a decision guide for CMU students. The fall-semester scenario, the monthly explorer tied to CMU travel periods and the final checklist all came from asking what a specific student would need to decide. The instructor’s feedback that the project should be more specific to CMU students pushed me in that direction, and the story became more useful as a result.

I also learned that a visualization needs interpretation. Interactivity alone did not communicate the conclusion: Participant B understood each measure but could not tell how they added up to a recommendation, and Participant A wanted the same explanation. The same data also produced different leaders depending on which part of the journey I examined. JFK leads for India service, Chicago–O’Hare leads for Pittsburgh service, and Newark leads only when both legs are considered together. The connected-dot plot was more effective than separate comparisons because it revealed strength and imbalance simultaneously. The final call to action then turned a descriptive story into an actionable planning method.

Finally, I learned to state data limitations plainly. Participant C wanted fares, and Participant A wanted total duration, but I did not have a consistent and defensible dataset for either across all five gateways. Filling those gaps with inconsistent fare or itinerary information would have weakened the analysis, so I described what the data can and cannot show. User and instructor feedback improved the framing, the chart explanations and the conclusion.

## Final deliverables

<div style="overflow-x: auto;" markdown="1">

| Deliverable | Link |
|-------------|------|
| Published Shorthand story | <a href="https://carnegiemellon.shorthandstories.com/which-u-s-gateway-best-connects-india-to-pittsburgh/index.html" target="_blank" rel="noopener noreferrer">Which U.S. Gateway Best Connects India to Pittsburgh?</a> |
| GitHub repository | <a href="https://github.com/Surabhi21072001/tswd-portfolio" target="_blank" rel="noopener noreferrer">Surabhi21072001/tswd-portfolio</a> |
| Part I writeup | [Final Project Part I](./final_project_surabhi.html) |
| Part II protocol and findings | [Final Project Part II](./final-project-part-two.html) |
| Part III final reflection | [Final Project Part III](./final-project-part-three.html) (this page) |
| India-service donut | [d3_india_donut](d3_india_donut/) |
| Pittsburgh route-flow map | [d3_pittsburgh_routes](d3_pittsburgh_routes/) |
| Gateway-balance connected-dot plot | [d3_balance_explorer](d3_balance_explorer/) |
| CMU monthly gateway explorer | [d3_gateway_explorer](d3_gateway_explorer/) |
{: style="min-width: 480px;"}

</div>

## References

- U.S. Department of Transportation, Bureau of Transportation Statistics. *T-100 Segment (All Carriers), 2025.* Source of the India-to-gateway and gateway-to-Pittsburgh departure counts. Accessed November 18, 2026. <a href="https://transtats.bts.gov/Fields.asp?QO_fu146_anzr=Nv4+Pn44vr45&amp;gnoyr_VQ=FMG" target="_blank" rel="noopener noreferrer">https://transtats.bts.gov/Fields.asp?QO_fu146_anzr=Nv4+Pn44vr45&amp;gnoyr_VQ=FMG</a>
- Carnegie Mellon University, Heinz College. *2026–27 academic calendar* (PDF). Source named in the monthly gateway explorer for its academic-period annotations. Link checked December 4, 2026. <a href="https://www.heinz.cmu.edu/sites/default/files/cmu-heinz-files/docs/heinz-academic-calendar2026-27.pdf" target="_blank" rel="noopener noreferrer">https://www.heinz.cmu.edu/sites/default/files/cmu-heinz-files/docs/heinz-academic-calendar2026-27.pdf</a>
- us-atlas (version 3). *states-10m.json.* U.S. state boundary data used in the Pittsburgh route-flow map, served by jsDelivr. <a href="https://cdn.jsdelivr.net/npm/us-atlas@3/states-10m.json" target="_blank" rel="noopener noreferrer">https://cdn.jsdelivr.net/npm/us-atlas@3/states-10m.json</a>
- Bostock, M. *D3.js* (version 7). JavaScript library used to build the four interactive visualizations, loaded from jsDelivr. <a href="https://cdn.jsdelivr.net/npm/d3@7" target="_blank" rel="noopener noreferrer">https://cdn.jsdelivr.net/npm/d3@7</a>
- *topojson-client* (version 3). JavaScript library used to draw the route-flow map, loaded from jsDelivr. <a href="https://cdn.jsdelivr.net/npm/topojson-client@3" target="_blank" rel="noopener noreferrer">https://cdn.jsdelivr.net/npm/topojson-client@3</a>
- Photographs used in the Shorthand story: see Image credits below.

## Image credits

- Airplane-wing photograph: <a href="https://www.pexels.com/photo/6105983/" target="_blank" rel="noopener noreferrer">Pexels photo 6105983</a>
- Map photograph: Nejc Soklič on <a href="https://unsplash.com/photos/a-map-of-the-world-with-a-plane-flying-over-it-xO4k5GJI-Kw" target="_blank" rel="noopener noreferrer">Unsplash</a>
- Airport-terminal photograph: <a href="https://www.pexels.com/photo/39342503/" target="_blank" rel="noopener noreferrer">Pexels photo 39342503</a>

## AI acknowledgment

AI tools, including ChatGPT, were used to assist with organizing project documentation, revising explanatory text, troubleshooting portions of the D3 implementation and identifying usability improvements. I reviewed and revised the generated material, verified the visualization behavior and links, and remained responsible for the data analysis, research findings, design decisions and final submission.

[Return to Portfolio](./)
