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
{{ <game_card row={row} /> }}
{% endfor %}
</div>
</div>
</div>
{% endif %}
{% endcomponent %}
