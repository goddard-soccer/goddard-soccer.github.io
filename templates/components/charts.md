{% component charts() %}
<div class="card mt-3 text-center bg-theme">
<div class="card-header text-center bg-light"><h5>Chart Party</h5></div>
<div class="card-body">
<div class="d-flex justify-content-center">
<div class="overflow-auto w-100">
<div id="chartPoints" style="width: 100%; height: 400px"></div>
<div id="chartGoalsFor" style="width: 100%; height: 400px"></div>
<div id="chartGoalsDiffer" style="width: 100%; height: 400px"></div>

<script src="/js/echarts.min.js"></script>
<script>
var teams = ["Green", "Orange", "Purple", "Red"];
var colors = ["green", "#ff6600", "purple", "red"];
var pointsData = [];
var goalsForData = [];
var goalsDiffData = [];
{% for team in ["Green", "Orange", "Purple", "Red"] %}
    {% set s = <stats team={team} /> %}
    {% set s = s | trim | split(pat=",") %}
    pointsData.push({{ (s[0] | int) * 3 + (s[1] | int) }});
    goalsForData.push({{ s[3] }});
    goalsDiffData.push({{ (s[3] | int) - (s[4] | int) }});
{% endfor %}

function bars(values) {
    return values.map(function (v, i) {
        return { value: v, itemStyle: { color: colors[i] } };
    });
}

var chartPoints = echarts.init(document.getElementById('chartPoints'));
var chartGoalsFor = echarts.init(document.getElementById('chartGoalsFor'));
var chartGoalsDiffer = echarts.init(document.getElementById('chartGoalsDiffer'));

var globalOption = {
    title: {
        text: 'Points',
        textStyle: {
            color: "white",
            fontSize: 24,
            fontFamily: "Lexend",
        },
        left: "center"
    },
    textStyle: { color: "white" },
    tooltip: {},
    xAxis: {
        data: teams,
        axisLine: {
            lineStyle: { color: "white" }
        },
        axisLabel: {
            textStyle: {
                fontSize: 16,
                color: "white",
                fontFamily: "Lexend",
            },
        }
    },
    yAxis: {
        axisLabel: {
            textStyle: {
                fontSize: 16,
                color: "white",
                fontFamily: "Lexend",
            },
        }
    },
    series: [
        {
            name: 'Points',
            type: 'bar',
            data: bars(pointsData),
            itemStyle: { barBorderRadius: 5 },
        }
    ]
};

var goalsForOption = {
    title: { text: 'Goals' },
    series: [ { name: 'Goals', data: bars(goalsForData) } ]
};

var goalsDifferOption = {
    title: { text: 'Differential' },
    series: [ { name: 'Differential', data: bars(goalsDiffData) } ]
};

chartPoints.setOption(globalOption);
chartGoalsFor.setOption(globalOption);
chartGoalsDiffer.setOption(globalOption);
chartGoalsFor.setOption(goalsForOption);
chartGoalsDiffer.setOption(goalsDifferOption);
</script>
</div>
</div>
</div>
</div>
{% endcomponent %}