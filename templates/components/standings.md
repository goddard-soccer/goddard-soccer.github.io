{% component standings() %}
{% set_global table = [] %}
{% for team in ["Orange", "Green", "Red", "Purple"] %}
    {% set s = <stats team={team} /> %}
    {% set s = s | trim | split(pat=",") %}
    {% set w = s[0] | int %}{% set d = s[1] | int %}{% set l = s[2] | int %}
    {% set gf = s[3] | int %}{% set ga = s[4] | int %}
    {% set pts = w * 3 + d %}
    {# Sort by points, then goal differential, then goals for #}
    {% set key = 0 - (pts * 1000000 + (gf - ga + 1000) * 1000 + gf) %}
    {% set_global table = [...table, {"team": team, "w": w, "d": d, "l": l, "pts": pts, "gf": gf, "ga": ga, "gd": gf - ga, "key": key}] %}
{% endfor %}
<div class="card text-center mt-3 bg-theme">
<div class="card-header bg-light"><h5>Standings</h5></div>
<div class="card-body">
<div class="col-12 d-flex justify-content-center">
<div class="overflow-auto">
<table>
<tr>
<th>Team</th>
<th>Wins</th>
<th>Draws</th>
<th>Losses</th>
<th>Points</th>
<th>For</th>
<th>Against</th>
<th>Differential</th>
</tr>
{% for t in table | sort(attribute="key") %}
<tr>
<td class="bg-{{ t.team | lower }} text-white">{{ t.team }}</td>
<td class="bg-light">{{ t.w }}</td>
<td class="bg-light">{{ t.d }}</td>
<td class="bg-light">{{ t.l }}</td>
<td class="bg-light">{{ t.pts }}</td>
<td class="bg-light">{{ t.gf }}</td>
<td class="bg-light">{{ t.ga }}</td>
<td class="bg-light">{{ t.gd }}</td>
</tr>
{% endfor %}
</table>
</div>
</div>
</div>
</div>
{% endcomponent %}
