---
collection: publications
permalink: /publications/51-icse27-test-oracle

title: "Practices, Challenges, and Needs in Functional Test Oracle Engineering: Insights from Practitioners"
authors: "<u>Mehedi Sun</u>, Jingjing Wu, Kevin Moran, Mattia Fazzini, and **Oscar Chaparro**"
venue_key: "icse27"
track: 
pages: "(to appear)"
date: 2027-04-19
doiurl: 

paperurl: 
package: 
notes: 
distinction: 
toolurl: 
---

**Abstract:** Functional test oracles are essential for determining whether software behaves as expected. However, engineering functional oracles is challenging because expected behavior is often hard to identify, verify, and maintain as systems evolve. Although prior work has studied test oracles and general software testing practices, little is known about how practitioners engineer functional test oracles in GUI-based systems in practice. We conducted a mixed-method study with 51 software practitioners, including follow-up interviews with 10 participants. Our results both confirm findings from prior work and lead to four novel insights. First, oracle knowledge is distributed across sources and people, and the people who decide what is correct are not always the people who write the checks. Second, interviewees reported that test maintainers often learn about changes in expected behavior too late in the development process, so the expected results in their tests become outdated, and weak checks can hide this drift. Third, interviewees often deliberately limited how much their checks verify, and generally did not have effective means of measuring oracle strength. Fourth, when practitioners ask generative AI to write tests for existing code, the AI often uses the expected results from that code, so the tests pass even when the code contains defects. These findings suggest that functional test oracle engineering needs its own artifacts, responsibilities, and reviews, such as a per-feature oracle specification confirmed by the person who decides correctness. Practitioners also need tools that measure oracle strength, trace each check to the source of its expected value, and make AI-generated oracles reviewable.
