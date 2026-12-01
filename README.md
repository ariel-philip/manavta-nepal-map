# Manavta Projects in Nepal — Interactive Map

An interactive terrain map of Nepal that shows where [Manavta Project](https://www.manavtaproject.org) works. Select a marker or a project card to fly to that location, read a short description, and open the project's page.

**Live map:** https://mactrevors349-afk.github.io/manavta-nepal-map/

I built this for Manavta Project, my homeroom teacher's NGO. It appears on the [Projects page](https://www.manavtaproject.org/projects-1) of their website.

## About Manavta Project
Manavta is a non-profit that works on water, sanitation and hygiene (WASH) in schools and villages in Nepal. It builds toilets, gets clean water to schools and runs hygiene lessons with teachers and students.

- **How it started:** in 2013 the founding team was working at a primary school in Lauke, Nepal. They saw that teenage girls stayed home during their periods because the school had no toilets. Keeping girls in school is still one of the main reasons for the work.
- **Toilets:** Manavta builds urine-diversion eco toilets. They separate urine and faeces, and both are turned into fertiliser for crops. The team also teaches each community how to build, use and maintain the toilets. Their view is that a toilet is only worth building if people will use it.
- **Values:** people first, honesty, quality, learning from mistakes, and empowering communities rather than handing things out.
- **Impact so far (from the website):** 600 students reached, 6 WASH education programmes delivered, 17 toilets built or restored.

## Projects on the map
| Project | Where | What happened |
|---|---|---|
| [Pilot Project](https://www.manavtaproject.org/nuwakot) | Shree Ram Janaki Primary School, Lauke Village, Nuwakot | Finished in March 2013, about 3 hours from Kathmandu. Four weeks of building toilets and running a hand-washing workshop with the community, which helped 105 students and 5 staff. |
| [Nepal Earthquake Project](https://www.manavtaproject.org/nepal-earthquake-project) | Jholunge, Sindhupalchowk | Started in November 2015, after the 25 April 2015 earthquake destroyed the village. With partner NGO Educating Nepal, the team built 3 urine-diverting toilets, plus greenhouses that use the fertiliser. They also trained 15 people to build and maintain the toilets and taught WASH lessons to 125 students at Suryoda Primary School. |
| [Namuna School](https://www.manavtaproject.org/projectnamuna) | Namuna Primary School, Jumla | Jumla is one of the most remote districts in Nepal. Manavta is the first group to run a WASH project at this school. The plan is a gender-friendly toilet block for more than 280 students, hygiene lessons for students and their families, and community campaigns with health workers, teachers and local artists. |
| [Project Kalika](https://www.manavtaproject.org/projectkalika) | Kalika Basic School, Tatopani, Jumla | Most of the 110 students are from the Dalit community, and they shared one broken toilet with no working water. So far Manavta has put in new toilet pans, laid pipes from a local spring to bring clean water, and repaired the taps and hand-washing station. Phase 2, starting February 2026, adds UV filtering for drinking water, WASH lessons for the whole community and possibly more toilets. |
| COVID-19 Emergency Response | Nepal | Manavta's emergency response to the COVID-19 pandemic. This project has no marker on the map, only a card. |

Find out more or donate at [manavtaproject.org](https://www.manavtaproject.org).

## Features
- Stylised SVG terrain map of Nepal with nearby rivers, cities, peaks and borders
- Project markers that zoom smoothly to each location, with a typed description and a "See more" link
- Zoom with the + / − / ⌂ buttons, by clicking the map and scrolling, or by pinching on touch screens
- Project cards below the map
- A single self-contained `index.html` file with no build step. Google Fonts is the only external resource.

## Usage
Open `index.html` in a browser, or host it with GitHub Pages:
**Settings → Pages → Deploy from branch → `main` / root**.

To embed it on a Squarespace page, paste the contents of `index.html` into a Code block. The stylesheet already includes rules that trim the section padding Squarespace adds.

## Editing projects
Projects are defined in the `PROJECTS` array in the script. Each one has a `name`, `place`, `lon`/`lat` and `url`, plus an optional `side` setting (`1` or `-1`) that picks which side the label sits on. Descriptions live in the `DESC` object, keyed by project name.
