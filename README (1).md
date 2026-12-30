# Replication domain simulator

An interactive simulator of DNA replication in one replication domain (~1 Mb). It places origins by inter‑origin distance (IOD), gives each domain one fork rate, starts origins with a limited amount of resources, and calculates **ΔROAT**: the difference in firing time between neighbouring origins. Many domains can be simulated at once to get a ΔROAT distribution that can be compared with DNA‑fiber measurements.

The whole simulator is one HTML file. You don't need to install anything.

## How to use it

**Online (no download):** open
`https://github.com/OriyaDemlich/replication-domain-simulator/replication-domain-simulator-v3.html`

**Offline:**
1. Download [`replication-domain-simulator-v3.html`](replication-domain-simulator-v3.html). On the file's page, use the **Download raw file** button.
2. Double‑click the file. It opens in any modern web browser (Chrome, Firefox, Edge, Safari).

The simulator runs entirely in your browser. No data is sent anywhere. An internet connection is only used to load the font; without it, a system font is used.

Inside the simulator, **Download simulator as HTML file** saves a copy of the page, so you can pass it on.

## What you can set

| Group | Setting | Default |
|---|---|---|
| Domain | Domain size, minimum and maximum | 900–1100 kb |
| Domain | DNA per micron | 2 kb/µm |
| Inter‑origin distance (IOD) | Mean and standard deviation (normal distribution) | 55 ± 5 µm |
| Fork rate (one per domain) | Mean, standard deviation and floor | 1 ± 0.5 µm/min, floor 0.1 |
| Resources | Amount of resources, as % of the number of origins (n) | 100% |
| Resources | Try time per resource, half‑life (exponential) | 5 min |
| ΔROAT | Leave out origins starting after | 60 min |
| Rules | Resource reuse after firing | Moves on when both forks of its origin finish |
| Rules | Origins after the cutoff in ΔROAT | Left out; only neighbouring origins are paired |

## How the model works

1. Domain length is drawn uniformly between the minimum and maximum size. Distances in µm are converted to kb with the "DNA per micron" value.
2. The first origin sits uniformly between 0 and IOD/2. Each next origin is placed one freshly sampled IOD further on, until the end of the domain. IOD is drawn from a normal distribution; values under 1 µm are redrawn. n is the number of origins in the domain.
3. The replicated span runs from 0 to the last origin plus half of its next sampled IOD (or the domain end, whichever comes first).
4. One fork rate is drawn for the whole domain from a normal distribution; values below the floor are redrawn. All forks in the domain run at this rate.
5. Every domain gets the same amount of resources: a set percentage of its own n, rounded to the nearest whole number, at least 1.
6. Each resource draws a try time from an exponential distribution with the set half‑life (the mean is the half‑life ÷ ln 2), and picks a free origin at random. The origin starts when the try time has passed.
7. After firing, a resource moves on once both forks of its origin have finished their stretch (default), moves on straight away, or is used up, depending on the reuse rule. When it moves on, it draws a new try time.
8. Resources keep trying until every origin has fired. Each origin copies the DNA from halfway to the previous origin to halfway to the next one.
9. ΔROAT is the difference between the start times of two neighbouring origins, in minutes. A pair that includes an origin that started after the cutoff is not measured; that origin still replicates its DNA.

## Outputs

- **One domain:** origin positions, firing times, a space–time diagram of the forks, the fraction replicated over time, and a table of every origin.
- **Many domains:** the pooled ΔROAT distribution (adjustable bins, counts or %), summary statistics, and **Download all ΔROAT values (CSV)** or **Copy as CSV**.

The CSV has one row per origin pair: domain, resources, origin_a, origin_b, start_a_min, start_b_min, delta_roat_min, distance_um, fork_rate_um_per_min.

## Citation and contact

Simon Lab. If you use this simulator, please cite: *(add reference)*. Questions: *(add contact)*.


