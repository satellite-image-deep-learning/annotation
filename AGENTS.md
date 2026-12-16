# Maintaining the annotation catalogue

* Follow [CONTRIBUTING.md](CONTRIBUTING.md) and its LLM prompt for every added or replaced external README link. Read [USABILITY.md](USABILITY.md) before assigning ratings.
* Search for aliases, redirected repositories and release posts. Keep one entry per tool and retain useful supporting links. Give independently usable forks and extensions separate rows.
* Update README.md and USABILITY.csv together. Distinguish raster import from coordinate preservation. Keep detailed evidence in the CSV and only a 3–10 word reason for yellow or red in the README. Sort within headings by green, yellow, red, unmarked.
* Run `python3 -I -m unittest discover -s .github/scripts`. Provide reports for new destinations and leave personal evidence confirmation to the contributor.
