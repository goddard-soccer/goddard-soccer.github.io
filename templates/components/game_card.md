{# One game from data/schedule.csv: winner bolded, "vs" until scores are in #}
{% component game_card(row: array) %}
<div class="col-sm-6">
<div class="card my-2">
<div class="card-header">
<div class="row">
<div class="col-3">Home</div>
<div class="col-6">{{ row[0] | date(format="%a, %b %e") }}</div>
<div class="col-3">Away</div>
</div>
</div>
<div class="card-body p-0">
<div class="row mx-auto">
{% if row[3] != "" and row[4] != "" %}
{% set h = row[3] | split(pat="(") | first | trim | int %}
{% set a = row[4] | split(pat="(") | first | trim | int %}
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
{% endcomponent game_card %}
