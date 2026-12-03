{% component schedule() %}
{% set data = load_data(path="data/schedule.csv", format="csv") %}
<div class="card mt-3 text-center bg-theme">
<div class="card-header bg-light"><h5>Schedule</h5></div>
<div class="card-body mx-auto">
<div class="row">
{% for row in data.records %}
{% if row[0] == "Break" %}
<div class="col-sm-12">
<div class="card my-2">
<div class="card-header">Break</div>
<div class="card-body p-2">{{ row[1] }}</div>
</div>
</div>
{% else %}
{{ <game_card row={row} /> }}
{% endif %}
{% endfor %}
</div>
</div>
</div>
{% endcomponent %}
