{% component next() %}
{% set data = load_data(path="data/schedule.csv", format="csv") %}
{# Game weeks run Saturday to Friday (matching the Saturday rebuild), so this
   week's games stay up with their scores until the next Saturday #}
{% set weekday = now() | date(format="%w") | int %}
{% set week_start_ts = now(timestamp=true) - ((weekday + 1) % 7) * 86400 %}
{% set week_start = week_start_ts | date(format="%Y-%m-%d") %}

{# Find the first game on or after the start of this week #}
{% set_global first = "" %}
{% for row in data.records %}
    {% if row[0] != "Break" and row[0] >= week_start %}
        {% set_global first = row[0] %}
        {% break %}
    {% endif %}
{% endfor %}

{% if first != "" %}
{# Show every game within a week of that first game day #}
{% set week_end = first | date(format="%s") | int + 6 * 86400 %}
<div class="card text-center mt-3 bg-theme">
<div class="card-header text-center bg-light"><h5>Next Games</h5></div>
<div class="card-body">
<div class="row">
{% for row in data.records %}
    {% if row[0] == "Break" or row[0] < first %}{% continue %}{% endif %}
    {% if row[0] | date(format="%s") | int > week_end %}{% break %}{% endif %}
<div class="col-sm-6">
<div class="card my-2">
<div class="card-header">
<div class="row">
<div class="col-3">Home</div>
<div class="col-6">{{ row[0] | date(format="%a, %b %e") }}</div>
<div class="col-3">Away</div>
</div>
</div>
<div class="card-body p-0 overflow">
<div class="row mx-auto">
{% if row[3] != "" and row[4] != "" %}
    {% set hp = row[3] | split(pat="(") %}
    {% set ap = row[4] | split(pat="(") %}
    {% set h = hp[0] | trim | int %}
    {% set a = ap[0] | trim | int %}
<div class="col-4 p-2 text-white bg-{{ row[1] | lower }}" style="border-radius: 0 0 0 5px">{{ row[1] }}</div>
<div class="col-2 p-2">{% if h > a %}<strong>{{ row[3] }}</strong>{% else %}{{ row[3] }}{% endif %}</div>
<div class="col-2 p-2">{% if a > h %}<strong>{{ row[4] }}</strong>{% else %}{{ row[4] }}{% endif %}</div>
<div class="col-4 p-2 text-white bg-{{ row[2] | lower }}" style="border-radius: 0 0 5px 0">{{ row[2] }}</div>
{% else %}
<div class="col-5 p-2 text-white bg-{{ row[1] | lower }}" style="border-radius: 0 0 0 5px">{{ row[1] }}</div>
<div class="col-2 p-2">vs</div>
<div class="col-5 p-2 text-white bg-{{ row[2] | lower }}" style="border-radius: 0 0 5px 0">{{ row[2] }}</div>
{% endif %}
</div>
</div>
</div>
</div>
{% endfor %}
</div>
</div>
</div>
{% endif %}
{% endcomponent %}
