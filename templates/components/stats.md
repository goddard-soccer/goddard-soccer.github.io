{# A team's totals from data/schedule.csv as "w,d,l,gf,ga". Scores may carry a
   "(PK)" suffix like "4 (5)", only the number before it counts #}
{% component stats(team: string) %}
{%- set data = load_data(path="data/schedule.csv", format="csv") -%}
{%- set_global w = 0 -%}{%- set_global d = 0 -%}{%- set_global l = 0 -%}
{%- set_global gf = 0 -%}{%- set_global ga = 0 -%}
{%- for row in data.records -%}
    {%- if row[0] == "Break" or row[3] == "" or row[4] == "" or (row[1] != team and row[2] != team) -%}{%- continue -%}{%- endif -%}
    {%- set hs = row[3] | split(pat="(") | first | trim | int -%}
    {%- set as_ = row[4] | split(pat="(") | first | trim | int -%}
    {%- set pf = hs if row[1] == team else as_ -%}
    {%- set pa = as_ if row[1] == team else hs -%}
    {%- set_global gf = gf + pf -%}{%- set_global ga = ga + pa -%}
    {%- if pf > pa -%}{%- set_global w = w + 1 -%}
    {%- elif pf < pa -%}{%- set_global l = l + 1 -%}
    {%- else -%}{%- set_global d = d + 1 -%}
    {%- endif -%}
{%- endfor -%}
{{ w }},{{ d }},{{ l }},{{ gf }},{{ ga }}
{%- endcomponent stats %}
