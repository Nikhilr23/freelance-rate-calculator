# Freelance Rate Calculator

A browser-only calculator for freelancers and consultants who want to translate an annual income goal into a sustainable hourly rate.

## Live demo
After GitHub Pages is enabled: `https://nikhilr23.github.io/freelance-rate-calculator/`

## Formula
```text
billable_hours = (52 - weeks_off) * hours_per_week * billable_pct
required_revenue = (target_income + overhead) / (1 - estimated_tax_rate)
minimum_rate = required_revenue / billable_hours
recommended_rate = minimum_rate * 1.15
```

## Why I built it
A quoted hourly rate has to cover more than time spent doing client work. This MVP makes non-billable capacity, overhead, time off, and a user-supplied tax estimate visible in one calculation.

## Tech
HTML, CSS, JavaScript. No backend, account, analytics, or data storage.

## Run locally
Open `index.html` in a browser.

## V2 ideas
Rate-sensitivity slider, project-rate conversion, downloadable scenario summary, saved scenarios.

> Planning tool only. Tax treatment varies by person and jurisdiction; the tax input is a user-supplied estimate, not tax advice.