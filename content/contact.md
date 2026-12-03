+++
title = "Contact"
path = "contact"
template = "page.html"
+++

<div class="card text-center my-3 bg-theme">
<div class="card-header bg-light"><h5>{{ page.title }}</h5></div>

<div class="card-body">
    <p class="card-text">
        Please email us at <a class="text-rainbow" href="mailto:{{ config.extra.email }}">{{ config.extra.email }}</a> or join our Microsoft Teams channel by searching "Goddard Sports" on your NASA teams and visiting the "Soccer" channel.
    </p>
    <div class="row g-0">
        <div class="col-md-6 mt-3">
            <a type="button" class="btn bg-button" href="mailto:{{ config.extra.email }}">Send an Email</a>
        </div>
        <div class="col-md-6 mt-3">
            <a type="button" class="btn bg-button" href="{{ config.extra.teams_url }}">Teams Page</a>
        </div>
    </div>
</div>
</div>
