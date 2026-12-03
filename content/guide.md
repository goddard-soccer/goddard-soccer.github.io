+++
title = "Guide"
path = "guide"
template = "page.html"
+++

<div class="card mt-3 bg-theme">
<div class="card-header text-center bg-light"><h5>Guide</h5></div>
<div class="card-body">

### Updating scores (easy)
- Scores live in `data/schedule.csv`, one game per line: `Date,Home,Away,HomeScore,AwayScore`
- Dates are `YYYY-MM-DD`, e.g. `2026-09-15,Purple,Red,3,5`
- Leave both scores empty for games that haven't been played yet: `2027-03-30,Red,Purple,,`
- Penalty kicks go in parentheses after the score, e.g. `4 (5)`; only the number before it counts toward standings
- `Break` lines (e.g. `Break,Labor Day,,,`) show as full width cards on the schedule
- Standings, charts and the Next Games card on the home page all update from this file
- You can edit it right on Github, the site rebuilds a few minutes after you commit

<div class="row px-3 text-center">
<div class="col-md-12 mt-3">
    <a type="button" class="btn bg-button col-6" href="https://github.com/goddard-soccer/goddard-soccer.github.io/blob/main/data/schedule.csv">Link to schedule.csv on Github</a>
</div>
</div>

### Updating pages (medium)
- Pages are in `content/`, shared layout in `templates/`, styles in `sass/styles.sass`
- For anything bigger than a typo, clone the repo and run zola locally to preview changes
- Quick fixes can also be made by editing the page directly on Github
- Pushing to `main` builds and publishes the site automatically

```bash
zola serve

# paste this url into a web browser to view changes live before pushing
localhost:1111

git diff # check the changes you made
git add . # this adds all, you can add individual files instead
git status # check that the files are correctly added
git commit -m "update message"
git push # website will update after a few minutes once this step is performed
```

### Updating rosters (hard)
- Download the sign up sheet responses as a csv from Google Sheets
- Run it through the roster generator, which writes `rosters.md` (public page) and `rosters2.md` (with skill ratings)
- Diff the generated `rosters.md` against `content/rosters.md` to make final corrections
- To view the rated page, copy it to `content/rosters2.md` and open `localhost:1111/rosters2`
- The rated page and the generated files are git ignored on purpose, please do not upload the skill levels publicly

```bash
cd static/docs
cp ~/Downloads/*Form\ Responses*.csv teams.csv
python3 teams.py # rosters.md
python3 teams.py -r # rosters2.md (ratings)

# manually diff the generated files with the current roster to do final corrections
diff rosters.md ../../content/rosters.md
cp rosters2.md ../../content/rosters2.md
```

### Updating the schedule (medium)
- Set `year` at the top of `scheduler.py` to the season's year
- Paste the output into `data/schedule.csv` (below the header line) and adjust as needed

```bash
python3 static/docs/scheduler.py
```

</div>
</div>
