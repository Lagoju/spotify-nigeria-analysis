# The Evolution of Nigerian Music on Spotify (2021–2026)

![Five Years of Spotify in Nigeria](images/five_years.png)

## Project Overview

This project examines the performance and representation of Nigerian music on Spotify through collected Nigerian chart data covering the broader 2021–2026 study period. It explores song performance and longevity, artist representation, chart concentration, collaborative releases and changes in the historical Nigerian Spotify chart.

The analysis combines aggregated daily and weekly chart-performance data, Spotify track metadata and archived historical chart snapshots. **Python** was used for data collection support, data preparation, identity resolution and statistical analysis, while **Power BI** was used to build an interactive five-page dashboard.

The central question behind the project is:

> **What do Nigerian Spotify chart records reveal about changes in song performance, artist representation, chart longevity and collaboration between 2021 and 2026?**

The project focuses on observable patterns in the collected chart data. It does not attempt to explain listener motivations, establish why particular songs became popular or measure the entire Nigerian music industry. Statistical associations are treated as descriptive evidence, not proof of causation.

### Project at a glance

| Item | Description |
|---|---|
| Study period | 2021–2026 |
| Song-level dataset | 5,233 chart-song records |
| Artists represented | 938 standardised artist names in the dashboard overview |
| Historical archive | 44 snapshots, February 2023–November 2026 |
| Historical observations | 8,800 chart rows |
| Historical chart size | Top 200 positions per snapshot |
| Main tools | Python, pandas, SciPy and Power BI |
| Final report | Five-page interactive Power BI dashboard |

**Important scope distinction:** the 2021–2026 period applies to the broader song-performance dataset. The archived historical chart analysis begins in February 2023 because equivalent snapshots for 2021 and 2022 were not available through the collection method used.

## Objectives

- Examine accumulated daily and weekly chart performance across the collected song records.
- Identify artists with the highest accumulated chart streams and strongest average song performance.
- Compare artist representation across available historical chart snapshots.
- Examine the distribution of chart longevity and the relationship between chart duration and accumulated streams.
- Investigate whether solo and collaborative songs show different chart-performance patterns.
- Identify artist partnerships with high combined chart-stream totals.
- Measure artist concentration and the distribution of chart representation.
- Document data collection, metadata matching, validation decisions and remaining limitations.
- Present the findings in an interactive Power BI report.

## Research Questions

1. Which artists and songs accumulated the highest chart-stream totals in the collected dataset?
2. Do the artists with the highest total streams also lead in average song performance and number-one achievements?
3. How did artist representation change across the available historical snapshots from 2023 to 2026?
4. How concentrated were chart appearances among the leading artists?
5. How long did songs remain represented in the daily chart, and how were chart durations distributed?
6. How strongly were accumulated daily chart streams associated with accumulated chart days?
7. Were collaborative songs associated with higher chart streams, longer chart duration or more number-one performances than solo songs?
8. Which artist pairs recorded the highest combined chart-stream totals?
9. How did the share of solo and collaborative songs vary by release year?
10. How did average daily streams differ across historical chart-position groups?

## Data Sources and Scope

The project uses three complementary data components. They serve different analytical purposes and are not treated as interchangeable sources.

| Data component | Source / collection route | Use in the project |
|---|---|---|
| Aggregated daily and weekly chart performance | Kworb Nigerian Spotify chart data | Song-level and artist-level performance, chart duration, peak position and accumulated chart metrics |
| Spotify track metadata | Spotify Web API search results and locally cached metadata | Track identification, artist credits, album information, release dates and ISRCs |
| Historical chart observations | Internet Archive captures of the Kworb Nigeria daily chart | Dated observations of the Nigerian Spotify Top 200 between February 2023 and November 2026 |

The historical archive was collected from the archived versions of the [Kworb Nigeria daily Spotify chart](https://kworb.net/spotify/country/ng_daily.html), using the Internet Archive's CDX index to identify available captures.

### Dataset scope

The principal song-performance dataset contains **5,233 chart-song records**. The associated Spotify identity-resolution file also contains 5,233 records and was integrated with the song-performance data using `track_key`.

The historical dataset contains **44 archived snapshots and 8,800 chart observations**. Each snapshot contains 200 chart positions:

| Year | Snapshots | Chart observations |
|---|---:|---:|
| 2023 | 11 | 2,200 |
| 2024 | 11 | 2,200 |
| 2025 | 12 | 2,400 |
| 2026 | 10 | 2,000 |
| **Total** | **44** | **8,800** |

The historical observations cover February 2023 to November 2026. The archive does not provide equivalent observations for 2021 and 2022. October 2024 and August 2026 are also absent from the collected snapshot sequence.

The 2026 observations are partial and end at the latest collected snapshot in November 2026. They should not be interpreted as a complete calendar-year result.

## Definitions and Measures

| Measure | Definition used in the project |
|---|---|
| Daily chart streams | The daily stream value recorded for a song in the aggregated chart-performance dataset or at a historical snapshot, depending on the analysis |
| Seven-day streams (`7Day`) | Streams recorded over the preceding seven days in a historical chart snapshot |
| Accumulated chart streams | The accumulated stream measure supplied in the chart-performance dataset; it is not total Spotify listening across all contexts |
| Daily chart days | Accumulated number of daily chart appearances for a song; appearances need not be consecutive |
| Weekly chart weeks | Accumulated weekly chart duration; this is a separate measure from daily chart days |
| Peak position | Highest chart position achieved by a song; a smaller position number indicates a higher rank |
| Artist representation | Frequency of an artist's appearance in the archived Top 200 snapshots |
| Average appearances per snapshot | Artist appearances divided by the number of available snapshots in the relevant year |
| Top-ten artist share | Share of chart positions attributed to the ten most represented primary artists in a snapshot or annual summary |
| HHI | Herfindahl–Hirschman Index calculated from artist shares; higher values indicate a more concentrated distribution |
| Effective number of artists | Reciprocal of HHI, used to express concentration as an equivalent number of equally represented artists |
| Solo song | A song with one credited artist in the available Spotify artist metadata |
| Collaborative song | A song with more than one credited artist in the available Spotify artist metadata |
| Unknown collaboration status | A song without sufficient credited-artist metadata for classification |
| Artist-pair chart streams | Combined chart streams attributed to a credited artist pair; totals can overlap across pairs |

Daily streams, seven-day streams and accumulated chart streams describe different measures and must not be added together. Daily chart days and weekly chart weeks are also distinct measures.

## Data Collection, Preparation and Validation

The project required several stages of collection and preparation because no single source contained all the information needed for the research questions.

### 1. Aggregated song and artist performance

The collected daily and weekly chart datasets were cleaned and organised into song-level and artist-level performance tables.

The main prepared files included:

- `song_performance_v1.csv` — 5,233 song-level records.
- `artist_performance_v1.csv` — 940 artist-level records.

The aggregated performance files provided measures such as accumulated streams, daily chart days, weekly chart weeks, peak position and number-one performance. However, they did not contain a complete dated observation for every chart entry. A separate historical collection was therefore required for snapshot-based trend analysis.

### 2. Spotify metadata retrieval and identity resolution

Spotify metadata was needed to enrich chart-song records with Spotify track IDs, credited artists, album details, release dates and ISRCs.

The candidate-search dataset contained:

| Item | Records |
|---|---:|
| Candidate-search rows | 16,168 |
| Unique Spotify track IDs | 13,713 |
| Chart songs represented by at least one candidate | 5,131 |
| Chart songs without a candidate | 102 |

Candidate results were not treated as confirmed matches automatically. Song titles and artist names are not unique recording identifiers, and different recordings can share similar names. Candidate comparisons and ISRC evidence were used to assess recording identity.

The identity-resolution output contained 5,233 records:

| Resolution status | Songs |
|---|---:|
| Single ISRC-supported candidate set | 2,794 |
| One competitive ISRC candidate | 923 |
| Multiple competing ISRC candidates requiring manual review | 1,414 |
| No candidate | 102 |
| **Total** | **5,233** |

The two ISRC-supported categories account for **3,717 records**, approximately 71.03% of the song dataset. These records represent approximately 81.26% of the daily chart streams and 81.21% of the weekly chart streams represented in the integrated dataset.

Ambiguous records were retained as ambiguous rather than forcing a match. This preserves the distinction between stronger identity evidence, cases requiring manual review and records without a candidate.

### 3. Historical chart collection

The aggregated chart data could not independently reconstruct changes between dated chart observations. To address this, archived versions of the Kworb Nigeria daily chart were identified through the Internet Archive's CDX index.

Python was used to retrieve archived HTML pages and extract the chart tables. The resulting dataset contained:

- 44 historical snapshots.
- 8,800 chart observations.
- 200 chart positions per snapshot.
- Four calendar years represented: 2023, 2024, 2025 and 2026.

The archive dates were retained as actual observation dates. The snapshots were not treated as continuous daily observations, and missing periods were not filled through interpolation.

### 4. Historical data cleaning and validation

The archived HTML tables were combined into a single historical dataset. Numeric chart metrics were converted to appropriate data types, capture dates were parsed, and fields such as `capture_year`, `capture_month` and `record_quality` were added.

The combined historical data was checked to confirm that:

- All 44 selected snapshots were present.
- Each snapshot contained 200 chart rows.
- Each snapshot contained 200 unique chart positions.
- No duplicate positions occurred within a snapshot.
- Artist and song-title fields were extracted.
- Numeric fields and capture dates had appropriate data types.
- Incomplete observations were identified and retained.

The cleaned historical file contained 8,800 rows and 19 columns. Two records for Qing Madi's **“Ole (w/ Bnxn)”** had missing chart metrics: the observations dated 2 August 2023 and 2 September 2023. They were retained and flagged as incomplete rather than being replaced with zero or deleted.

### 5. Integrating chart performance and Spotify metadata

The song-performance dataset and Spotify identity-resolution dataset were joined using `track_key` with a one-to-one left merge.

Validation confirmed:

- 5,233 original song records.
- 5,233 identity-resolution records.
- 5,233 integrated records.
- No unmatched song keys.
- No unmatched identity keys.
- No duplicate `track_key` values introduced by the merge.

The integrated dataset therefore preserved all 5,233 original song records.

### 6. Artist-name standardisation and duplicate identity checks

A controlled mapping was used for confirmed artist-name variations, including `Bnxn` to `BNXN` and `OMAH LAY` to `Omah Lay`. Original names were retained, while standardised names were used for grouping and analysis.

The mapping reduced the number of distinct historical artist-name strings from 450 to 448. Broad fuzzy matching was avoided because similar names do not necessarily identify the same artist.

The identity audit also identified 83 Spotify track IDs appearing in multiple chart records and six ISRCs associated with multiple Spotify IDs. These records were not automatically deleted or merged. A repeated Spotify identifier does not, by itself, prove that a chart record is invalid; reissues, migrations and version differences can complicate identity resolution.

## Data Collection Challenges and Decisions

### One month of Spotify metadata retrieval

Retrieving metadata for thousands of chart songs was one of the most demanding parts of the project. The process extended over approximately **one month** and involved candidate searches, evaluating possible matches, handling API responses, storing metadata locally and building a reusable cache.

The process was complicated by changes and restrictions in Spotify's developer environment. The documented issues included:

- Changes to development-mode access requirements in February 2026, including a Premium requirement for app owners under the updated arrangements.
- A maximum search result limit of 10.
- Removal of the batch `/tracks?ids=` endpoint.
- Removal of the `/artists/{id}/top-tracks` endpoint.
- Removal of track popularity from the available track metadata.
- A rate-limit response with `Retry-After: 85205`, equivalent to approximately 23 hours and 40 minutes before requests could be retried.

Rather than repeatedly retrying restricted requests or relying on paid alternatives, the project retained the candidate-search results and reused previously collected metadata.

### Recovering the local Spotify cache

The local `spotify_cache/track_cache.json` file became corrupted and could no longer be read as valid JSON. A complete recovered cache containing **13,713 records** was restored to the active project directory. The restored track IDs were checked, and the damaged original was retained separately as `track_cache_damaged_before_restore.json`.

This recovery preserved the metadata already collected and avoided repeating the retrieval process.

### Other analytical challenges

| Challenge | Decision or response |
|---|---|
| No common identifier between Kworb chart records and Spotify metadata | Used candidate searches, artist/title comparisons and ISRC evidence |
| Multiple plausible Spotify recordings | Preserved ambiguous candidates for manual review rather than forcing matches |
| Irregular historical archive coverage | Retained actual capture dates and visible gaps; did not interpolate |
| Artist-name variations | Applied controlled mappings while retaining original names |
| Incomplete historical chart metrics | Kept the records and marked them as incomplete |
| Different stream and duration definitions | Analysed daily, seven-day, accumulated, daily-duration and weekly-duration measures separately |
| Repeated Spotify IDs and ISRCs | Audited repeated identifiers without automatically deleting chart records |
| Multi-artist partnership attribution | Explained overlapping pair totals and avoided treating them as unique network-wide streams |

## Python Analysis and Key Findings

The analysis covered song performance, artist performance, historical chart representation, artist concentration, song longevity and collaborations.

### 1. Overall song and artist performance

The dashboard overview summarises the scale of the collected song dataset.

| Overview measure | Result |
|---|---:|
| Songs analysed | 5,233 |
| Artists represented | 938 |
| Total accumulated daily chart streams | 11,179,204,563 (approximately 11.18bn) |
| Average daily chart duration | 66.53 days |

The average chart duration is calculated from **4,983 songs with available daily chart-duration data**. The median is only **9 days**, showing that a smaller number of long-running songs substantially raises the mean. The remaining 250 records have unavailable daily chart duration and are not treated as zero-day performances.

#### Leading artists by accumulated daily chart streams

| Rank | Artist | Daily chart streams |
|---:|---|---:|
| 1 | Asake | 1.09bn |
| 2 | Seyi Vibez | 543.7m |
| 3 | BNXN | 444.7m |
| 4 | ODUMODUBLVCK | 419.9m |
| 5 | Wizkid | 419.5m |
| 6 | Davido | 412.5m |
| 7 | FOLA | 401.6m |
| 8 | Burna Boy | 348.6m |
| 9 | Young Jonn | 345.6m |
| 10 | Rema | 308.2m |

Asake leads the ranking by a substantial margin, with approximately twice the accumulated chart streams of Seyi Vibez in second place. The ranking combines performance across an artist's songs and favours artists with more charted songs as well as artists with stronger individual performances.

The underlying artist-performance analysis applies a minimum threshold of **ten songs per artist**. It is therefore not an unrestricted ranking of every artist represented in the full song dataset. Where a song has multiple credited artists, artist-level attribution can contribute to more than one artist's total.

#### Songs by release year

| Release category | Songs |
|---|---:|
| Before 2020 | 143 |
| 2020 | 90 |
| 2021 | 225 |
| 2022 | 1,186 |
| 2023 | 1,012 |
| 2024 | 893 |
| 2025 | 997 |
| 2026 | 585 |
| Unknown | 102 |
| **Total** | **5,233** |

The 2022 group is the largest release-year category, followed by 2023 and 2025. The presence of older songs shows that the collected chart dataset includes catalogue recordings as well as recent releases.

These counts describe the release-year composition of the collected chart songs. They do not measure the total number of Nigerian songs released in each year or establish industry-wide changes in music production. Spotify release metadata may also reflect a reissue or album release date rather than the original recording date. The 2026 group is partial.

#### Highest accumulated song-level chart streams

The leading songs in the dashboard's accumulated daily chart-stream ranking include:

| Rank | Song | Approximate chart streams |
|---:|---|---:|
| 1 | Remember | 80m |
| 2 | Awolowo | 67m |
| 3 | Lonely At The Top | 63m |
| 4 | Nzaza | 62m |
| 5 | WITH YOU | 61m |
| 6 | Terminator | 61m |
| 7 | Joy is Coming | 60m |
| 8 | Dealer | 60m |
| 9 | Doha | 58m |
| 10 | You | 57m |

These are accumulated chart-stream values, not single-day peaks or total Spotify streams across all countries and listening contexts.

### 2. Artist representation and different dimensions of success

The artist analysis compares historical chart representation, number-one songs and average daily chart streams per song. These measures capture different dimensions of performance and should not be treated as interchangeable.

#### Historical artist representation

Average appearances per snapshot account for the different numbers of archived snapshots available in each year.

| Year | Asake's average appearances per snapshot |
|---|---:|
| 2023 | 15.36 |
| 2024 | 16.73 |
| 2025 | 12.25 |
| 2026 | 22.40 |

Asake leads the ten selected artists in each year shown. His representation increased in 2024, declined in 2025 and reached its highest observed average in the available 2026 snapshots. The 2026 result is partial.

Other artists in the historical comparison include BNXN, Burna Boy, Davido, ODUMODUBLVCK, Omah Lay, Seyi Vibez, Shallipopi, Wizkid and Young Jonn. Their different trajectories show that chart representation changes across the observed snapshots rather than following one pattern for every artist.

The ten artists are selected by overall representation in the available historical period. The measure is based on standardised primary artist names; featured artists are not consistently counted as separate primary artists.

#### Artists with the most number-one songs

| Rank | Artist | Number-one songs |
|---:|---|---:|
| 1 | Asake | 19 |
| 2 | Rema | 11 |
| 3 | Burna Boy | 10 |
| 3 | Wizkid | 10 |
| 5 | BNXN | 9 |
| 6 | Davido | 8 |
| 7 | Olamide | 7 |
| 8 | Ayra Starr | 6 |
| 8 | Seyi Vibez | 6 |
| 10 | ODUMODUBLVCK | 5 |
| 10 | Omah Lay | 5 |
| 10 | Shallipopi | 5 |
| 10 | Zinoleesky | 5 |
| 14 | Kizz Daniel | 3 |
| 14 | Young Jonn | 3 |

The ranking counts songs that reached number one, not the number of days they remained at the top. As with the artist-performance analysis, the underlying dataset includes artists with at least ten songs. The table is not a complete ranking of every artist who achieved a number-one position.

#### Average daily chart streams per song

| Rank | Artist | Average streams per song |
|---:|---|---:|
| 1 | FOLA | 16.7m |
| 2 | Asake | 13.8m |
| 3 | Wizkid | 7.6m |
| 4 | Mavo | 7.6m |
| 5 | BNXN | 7.3m |
| 6 | Seyi Vibez | 7.2m |
| 7 | Ayo Maff | 7.1m |
| 8 | Rema | 6.7m |
| 9 | Omah Lay | 6.7m |
| 10 | Young Jonn | 6.6m |

FOLA ranks first in average streams per song despite ranking seventh in total artist streams. Asake leads in total chart streams, number-one songs and historical representation, while ranking second in average streams per song. Rema ranks second in number-one songs but tenth in total artist streams.

These differences demonstrate why artist performance should not be evaluated through accumulated streams alone. Average values can be influenced by unusually successful songs and do not mean that every song by an artist performs at that level.

### 3. Artist concentration and chart diversity

Artist concentration was examined using top-ten artist share, the Herfindahl–Hirschman Index (HHI), effective number of artists and unique primary-artist counts.

| Year | Average top-ten artist share | HHI | Effective artists | Average unique artists |
|---|---:|---:|---:|---:|
| 2023 | 43.09% | 0.030 | 35.59 | 83.27 |
| 2024 | 44.96% | 0.030 | 33.63 | 78.46 |
| 2025 | 43.13% | 0.029 | 35.26 | 78.92 |
| 2026 | 47.75% | 0.036 | 29.55 | 83.00 |

The 2026 snapshots show the highest average top-ten share and HHI, alongside the lowest effective number of artists. This indicates a more concentrated distribution of chart appearances in the available 2026 observations.

However, 2026 is a partial year, and the historical archive is irregular. The figures describe the distribution of primary-artist chart appearances in the collected snapshots; they are not measures of listener market share or the percentage of Nigerian Spotify users listening to particular artists.

### 4. Song performance and chart longevity

The daily chart-duration data is strongly right-skewed.

| Statistic | Daily chart days |
|---|---:|
| Songs with available duration | 4,983 |
| Missing duration | 250 |
| Mean | 66.53 days |
| Median | 9 days |
| 25th percentile | 2 days |
| 75th percentile | 55 days |
| 90th percentile | 203 days |
| 95th percentile | 343 days |
| Maximum in the song-level analysis | 1,520 days |

The longevity distribution is:

| Longevity category | Songs |
|---|---:|
| Very Short (1–7 days) | 2,318 |
| Short (8–30 days) | 1,078 |
| Moderate (31–90 days) | 640 |
| Long (91–180 days) | 391 |
| Very Long (over 180 days) | 556 |
| Missing daily duration | 250 |
| **Total** | **5,233** |

Among the 4,983 songs with available daily duration:

- Approximately **46.5%** accumulated 1–7 chart days.
- Approximately **68.2%** accumulated no more than 30 chart days.
- Approximately **81.0%** accumulated no more than 90 chart days.
- Approximately **11.2%** accumulated more than 180 chart days.

The Spearman correlation between accumulated daily chart streams and daily chart days is approximately **+0.887**, indicating a strong positive association. Songs with longer chart presence generally accumulate more streams. However, both measures are accumulated values: a longer chart run creates more opportunities to accumulate streams. The correlation does not establish that longevity independently causes higher streaming performance.

Daily and weekly chart duration are related but distinct. In the matched song records, daily and weekly duration have a Spearman correlation of approximately +0.977. This does not make daily days and weekly weeks interchangeable.

**Chart-longevity ranking qualification:** the dashboard displays *Terminator* at 1,835 accumulated days, while the song-level analysis records a maximum of 1,520 days. The discrepancy may result from aggregation by song title rather than a unique song identifier. The 1,835-day value should therefore be treated as unverified until the visual's grouping is checked. Chart days also represent accumulated appearances, not necessarily consecutive days.

### 5. Solo songs and collaborations

Songs were classified using Spotify's credited artist metadata: one credited artist indicates a solo song, while more than one credited artist indicates a collaboration.

| Classification | Songs | Share |
|---|---:|---:|
| Solo | 2,852 | 54.50% |
| Collaboration | 2,279 | 43.55% |
| Unknown | 102 | 1.95% |
| **Total** | **5,233** | **100%** |

Collaborative releases account for a substantial part of the collected dataset, although solo songs remain the larger group.

#### Solo versus collaboration performance

| Measure | Collaboration | Solo |
|---|---:|---:|
| Mean daily chart streams | 2,298,695 | 2,261,724 |
| Median daily chart streams | 124,979 | 152,128 |
| Mean chart days | 62.64 | 71.30 |
| Median chart days | 9 | 10 |
| Number-one song rate | 3.65% | 3.12% |

Collaborations have a slightly higher mean daily chart-stream value, but solo songs have a higher median and slightly longer mean and median chart duration. The difference between mean and median is important because unusually high-performing songs can raise the mean.

Mann–Whitney U tests were used to compare the performance distributions:

| Measure | p-value | Result at the 0.05 level |
|---|---:|---|
| Daily chart streams | 0.0523 | Not statistically significant |
| Chart duration | 0.2657 | Not statistically significant |

The tests do not establish a statistically significant difference between solo and collaborative songs at the 5% level. This does not prove that the two groups perform identically; it means the analysis did not establish a sufficiently strong difference. The comparisons are descriptive and do not show that collaboration causes better or worse performance.

#### Leading artist partnerships by combined chart streams

| Rank | Artist partnership | Combined chart streams |
|---:|---|---:|
| 1 | Asake – Wizkid | 229m |
| 2 | DJ Tunez – Wizkid | 125m |
| 3 | Asake – Young Jonn | 103m |
| 4 | Asake – Olamide | 92m |
| 5 | Bella Shmurda – FOLA | 85m |
| 6 | ODUMODUBLVCK – Shallipopi | 84m |
| 7 | BNXN – Ruger | 80m |
| 8 | Ayo Maff – Fireboy DML | 68m |
| 9 | Muyeez – Seyi Vibez | 67m |
| 10 | FOLA – Kizz Daniel | 67m |

Asake–Wizkid leads the displayed partnership ranking. These figures are combined chart streams attributed to artist pairs, not independent measures of each artist's contribution.

A song with three or more credited artists can contribute to multiple artist-pair records. As a result, partnership totals can overlap and must not be added together to calculate unique network-wide streams. The ranking is based on combined chart streams, not partnership frequency.

The separate partnership-frequency analysis found DJ Tunez–Wizkid together in 11 records, BNXN–Ruger in 8 and Lojay–Sarz in 8.

#### Collaboration share by release year

| Release year | Collaboration share | Solo share |
|---|---:|---:|
| 2021 | 44.89% | 55.11% |
| 2022 | 42.16% | 57.84% |
| 2023 | 43.48% | 56.52% |
| 2024 | 50.06% | 49.94% |
| 2025 | 42.53% | 57.47% |
| 2026 | 46.84% | 53.16% |

Collaboration reached its highest share in the 2024 release-year group, narrowly exceeding half of the songs. Its share declined in 2025 and increased again in 2026. The pattern fluctuates rather than showing a consistent upward trend. The 2026 category is partial, and these percentages describe the composition of the collected dataset, not every Nigerian release.

### 6. Historical chart trends, 2023–2026

The historical analysis uses 44 irregularly spaced archived snapshots of the Nigerian daily Top 200 chart. It therefore describes changes between available observations, not continuous daily or monthly growth.

#### Combined daily streams across snapshots

The combined daily streams of the captured Top 200 records show an overall upward movement across the observed period. The earliest displayed observation is approximately **1.8 million**, while the highest labelled observation in 2026 is approximately **15.5 million**.

The line fluctuates between snapshots, including declines after higher observations. The comparison indicates that the combined daily stream values of the captured chart records were substantially higher in some later observations than in the earliest displayed observation. It is not an exact measure of continuous growth in all Nigerian Spotify listening. The total is calculated from the daily `Streams` metric across the captured chart records in each snapshot.

#### Average daily streams by chart-position group

| Chart-position group | Average daily streams |
|---|---:|
| Top 10 | 151,000 |
| 11–50 | 67,000 |
| 51–100 | 36,000 |
| 101–150 | 25,000 |
| 151–200 | 20,000 |

The Top 10 averaged approximately 151,000 daily streams per chart record, compared with approximately 20,000 for positions 151–200. Using the rounded dashboard values, the Top 10 average is about **7.6 times** the average for positions 151–200.

Average streams decline across each lower chart-position group. This is a descriptive relationship: daily streaming activity is closely related to chart ranking, and the visual does not establish that chart position independently causes streams to increase. The groups contain different numbers of positions, so the chart compares average streams per record rather than total streams across each group.

The historical analysis also found a Spearman correlation of approximately **−0.665** between chart position and daily streams, and **−0.680** between chart position and seven-day streams. Daily and seven-day streams had a positive Spearman correlation of approximately **+0.913**.

## Power BI Report

The Power BI report presents the analysis across five pages.

| Page | Title | Focus | Main content |
|---|---|---|---|
| 1 | Five Years of Spotify in Nigeria | Overview | Dataset KPIs, leading artists, release-year composition and top songs |
| 2 | The Artists Shaping Nigeria's Spotify Charts | Artist landscape | Historical artist representation, number-one songs and average streams per song |
| 3 | The Songs Behind the Numbers | Song performance | Chart longevity, streams versus duration and longevity distribution |
| 4 | The Power of Collaboration | Collaboration | Solo versus collaborative performance, artist partnerships and collaboration share by release year |
| 5 | The Evolution of Nigeria's Spotify Charts | Historical trends | Combined snapshot streams, artist representation and streams by chart-position group |

### Dashboard Screenshots

#### 1. Five Years of Spotify in Nigeria

![Overview dashboard](images/five_years.png)

- Summarises the 5,233-song dataset, 938 represented artists, accumulated daily chart streams and average chart duration.
- Compares leading artists and songs by accumulated daily chart streams.
- Shows the release-year composition of the collected song records.

#### 2. The Artists Shaping Nigeria's Spotify Charts

![Artist landscape dashboard](images/the_artists.png)

- Compares artist representation across the available historical snapshots.
- Ranks artists by number-one songs and average daily chart streams per song.
- Demonstrates how artist rankings differ depending on the performance measure used.

#### 3. The Songs Behind the Numbers

![Song performance dashboard](images/the_songs.png)

- Examines accumulated chart duration and the distribution of song longevity.
- Compares accumulated daily chart streams with accumulated chart days.
- Highlights the distinction between short chart appearances and extended chart persistence.

#### 4. The Power of Collaboration

![Collaboration dashboard](images/the_collabs.png)

- Compares solo and collaborative song performance.
- Displays leading artist partnerships by combined chart-stream totals.
- Tracks the share of collaborative and solo songs by release year.

#### 5. The Evolution of Nigeria's Spotify Charts

![Historical trends dashboard](images/historical.png)

- Shows combined daily chart streams across archived historical snapshots.
- Compares artist representation across 2023–2026.
- Examines average daily streams across five chart-position groups.

## Data Model

The Power BI model uses two dimension tables and seven imported analytical tables.

### Dimension tables

- `dim_artist` — a consolidated list of standardised artist names used to filter the artist-related fact tables.
- `dim_year` — a consolidated list of capture years used to filter historical chart and yearly artist-performance data.

### Analytical tables

| Table | Rows | Purpose |
|---|---:|---|
| `song_performance` | 5,233 | Integrated song-level chart performance and Spotify metadata |
| `artist_performance` | 126 | Artist-level performance summary for artists meeting the minimum song threshold |
| `historical_charts` | 8,800 | Dated chart observations from the 44 archived snapshots |
| `yearly_artist_performance` | 794 | Normalised artist representation by historical snapshot year |
| `artist_concentration` | 4 | Annual artist-concentration summary |
| `collaboration_performance` | 2 | Solo-versus-collaboration summary |
| `artist_partnerships` | 3,292 | Artist-pair frequency and combined chart-stream information |

The `dim_artist` dimension has active one-to-many, single-direction relationships with `song_performance`, `artist_performance`, `historical_charts` and `yearly_artist_performance`.

The `dim_year` dimension filters `historical_charts` and `yearly_artist_performance` by capture year. The summary tables `artist_concentration`, `collaboration_performance` and `artist_partnerships` are intentionally left disconnected in the current model because their structures do not support the same straightforward dimension relationships without introducing ambiguous filtering.

## Repository Structure

The repository is organised into data, dashboard, notebook and image directories.

```text
spotify-nigeria-analysis/
│
├── README.md
│
├── data/
│   ├── raw/
│   └── cleaned/
│       ├── kworb/
│       └── python_exports/
│
├── images/
│   ├── five_years.png
│   ├── the_artists.png
│   ├── the_songs.png
│   ├── the_collabs.png
│   └── historical.png
│
├── power-bi/
│
└── notebooks/
```

The `data/raw/` directory contains source data, while `data/cleaned/` contains prepared datasets. The `kworb/` and `python_exports/` subdirectories organise cleaned chart data and Python-generated exports. The `images/` directory contains the five dashboard screenshots. The Power BI report and analysis notebooks are organised in `power-bi/` and `notebooks/`, respectively.

## Tools and Skills Demonstrated

- **Python:** data loading, cleaning, integration, validation and analysis.
- **pandas and NumPy:** tabular data manipulation, aggregation, feature creation and data-quality checks.
- **SciPy / statistical analysis:** Spearman correlation and Mann–Whitney U tests.
- **Web data extraction:** retrieving archived HTML pages and extracting chart tables.
- **API data collection:** Spotify search, candidate retrieval, response handling and local metadata caching.
- **Record linkage:** candidate matching, ISRC-based identity resolution and preservation of ambiguous matches.
- **Data validation:** uniqueness checks, one-to-one merge validation, missing-value audits and duplicate-identifier investigation.
- **Power BI:** data modelling, relationships, DAX measures, report design and interactive visualisation.
- **Analytical communication:** presenting findings while distinguishing descriptive evidence, uncertainty and limitations.

## Limitations of the Project

1. **Historical coverage:** The archived chart dataset begins in February 2023 and contains 44 irregularly spaced snapshots. There are no equivalent snapshots for 2021 and 2022, and some months are missing. The historical analysis cannot provide a continuous account of chart changes across the full 2021–2026 period.
2. **Chart-data scope:** Kworb's Nigerian Spotify chart records do not represent every song streamed by Nigerian Spotify users. The project does not measure all Spotify listening in Nigeria or music consumption on YouTube, Apple Music, Audiomack, radio or other platforms.
3. **Spotify identity resolution:** Of 5,233 song records, 3,717 have ISRC-supported identity evidence, 1,414 require manual review because of competing candidates, and 102 have no candidate. Metadata-dependent analyses therefore do not have equal identity certainty for every record.
4. **Artist attribution:** Artist-name standardisation addresses confirmed variations, but yearly historical representation primarily uses the standardised primary artist. Featured artists are not consistently counted as separate primary artists.
5. **Song and artist metrics:** Accumulated streams, average streams per song, peak position, chart duration and historical appearances measure different aspects of performance. No single metric provides a complete measure of song or artist success.
6. **Chart longevity:** Daily chart days are accumulated appearances, not necessarily consecutive days. The 250 missing daily-duration values are unavailable observations, not zero-day performances.
7. **Release-date metadata:** Spotify release dates can reflect reissues or album release dates rather than the original recording date. Release-year counts describe the collected dataset, not the total annual output of Nigerian music.
8. **2026 is incomplete:** The available observations end in November 2026. Annual representation, concentration and release-year comparisons for 2026 should be treated as partial.
9. **Collaboration comparisons:** The solo-versus-collaboration results are descriptive. The Mann–Whitney U tests did not establish statistically significant differences at the 5% level, and the analysis does not show that collaboration causes higher or lower performance.
10. **Artist-pair overlap:** A song with multiple credited artists can contribute to more than one artist-pair total. Partnership stream totals overlap and cannot be summed as unique network-wide streams.
11. **Historical snapshot comparisons:** Snapshot intervals are irregular. The combined stream line represents observed archive captures, not continuous daily growth. Missing periods were not interpolated.
12. **Historical chart metrics:** Two historical records have incomplete chart metrics. Missing values were retained rather than replaced with zero.
13. **Artist ranking threshold:** The artist-performance ranking includes artists with at least ten songs. The number-one ranking is therefore not a complete list of every artist with a song that reached the top position.
14. **Longevity ranking discrepancy:** The dashboard displays *Terminator* at 1,835 accumulated days, while the song-level analysis records a maximum of 1,520 days. The displayed value may reflect title-level aggregation and should be verified before being used as a definitive song-level result.
15. **Generalisability:** The project does not directly examine music revenue, royalties, production economics, listener demographics, within-country listening geography, radio airplay, live performances or the cultural factors that influence musical popularity.

## Overall Conclusion

The collected Nigerian Spotify chart data reveal several dimensions of performance between 2021 and 2026. Asake stands out across accumulated artist chart streams, number-one songs and historical chart representation, while FOLA leads the average-streams-per-song ranking. These differences show that artist dominance depends on the measure being considered.

Song chart longevity is highly uneven: approximately 68.2% of songs with available daily-duration data accumulated no more than 30 chart days, while approximately 11.2% exceeded 180 days. Accumulated daily chart streams and chart duration have a strong positive association, although this relationship does not establish causation.

Collaborations account for 43.55% of the analysed songs, but the statistical comparisons do not establish a significant performance difference between collaborative and solo songs. Collaboration share fluctuates by release year rather than showing a consistent upward trend.

The historical snapshots show higher combined daily stream values in some later observations and a strong relationship between chart position and daily streams. Asake leads the selected artists in average historical representation across the observed years. These historical findings apply to the 44 available snapshots from February 2023 to November 2026, not to a continuous five-year record.

Overall, the project shows that Nigerian Spotify chart performance is multidimensional: accumulated streams, song longevity, artist representation, number-one achievements and collaboration patterns reveal different aspects of the chart environment. The findings should be understood as evidence from the collected Nigerian Spotify chart records, not as a complete account of Nigerian music consumption or the entire music industry.

## Sources and Further Reading

- [Kworb — Spotify Nigeria Daily Chart](https://kworb.net/spotify/country/ng_daily.html).
- [Internet Archive](https://web.archive.org/) — archived captures used to identify historical versions of the Kworb chart.
- [Spotify for Developers — Web API documentation](https://developer.spotify.com/documentation/web-api) — reference for Spotify metadata and API access.
- Spotify track metadata retrieved through the Spotify Web API during the project's collection process.

Consult the original source pages and Spotify documentation for source definitions, access conditions and permitted reuse.

## Disclaimer

This is an independent portfolio and learning project. It is not affiliated with, endorsed by or an official publication of Spotify, Kworb or the Internet Archive.

The analysis is based on collected Nigerian Spotify chart records and the metadata available during the project. Figures and conclusions are subject to the source coverage, identity-resolution uncertainty, archive gaps and methodological limitations described above.

The project does not claim to measure all Nigerian music consumption or establish the causes of chart performance. Associations and correlations are descriptive and should not be interpreted as evidence of causation.
