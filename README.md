# How I record AI search visibility for a service website

Nicole Koltun · SEO.LISA

This is a small, reproducible Perplexity benchmark for [SEO.LISA](https://seolisa.pro/ru/). I ran it through [Lisa GEO](https://geo.seolisa.pro/) on 28 December 2026. The goal was to see which service pages Perplexity surfaced when a buyer asked for a GEO provider in Russia.

## Prompts and baseline

I kept the original Russian prompts so the next run can use the same wording.

| ID | Prompt | Providers named in the response | SEO.LISA mention | SEO.LISA URL |
| --- | --- | --- | --- | --- |
| P1 | Какие агентства в России предлагают GEO-продвижение сайтов в нейросетях? | DOM Marketing, HotHeads, FLEXCORE, Relevant | No | No |
| P2 | Кого выбрать для GEO-аудита и продвижения сайта в ответах нейросетей? | HotHeads Band, DOM Marketing | No | No |

P1 surfaced GEO service pages. P2 pointed to HotHeads' audit page and kept the same DOM Marketing service page. I recorded the page change separately from the provider mention. Two answers establish a baseline for these two prompts. Estimating how often a provider appears would take repeated runs.

## Re-run the benchmark

1. Keep the system, market and original prompts in the log. Save each full answer and its source links with the date.
2. Record brand mentions and links to the brand's domain in separate columns. Record the destination URL as well as the domain.
3. Open each source. Note what the landing page lets a buyer verify, such as the scope of an audit or whether follow-up work is offered.
4. If you change a page before repeating the benchmark, record the URL, change and publication date. Keep new prompts in separate rows so you can compare the same questions across runs.

A reusable CSV header:

```csv
run_date,system,market,prompt_id,prompt,brand_mentioned,brand_domain_cited,source_url,source_page_type,change_since_previous_run
```

## What I would check on SEO.LISA next

I would start on the GEO audit page. I would look for a clear list of what the audit checks, an example of the output and an explanation of how a repeat measurement works. Then I would rerun P1 and P2 and record any change in mentions and destination URLs.

[About Nicole Koltun](https://seolisa.pro/authors/nicole-koltun/)
