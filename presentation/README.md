

<!-- README.md is generated from README.qmd. Please edit that file -->

# PhD milestone presentation: final review

<!-- badges: start -->

<!-- badges: end -->

Slides and notes for a PhD milestone presentation (17 April 2026) in
Melbourne, Australia.

#### Structure

- Introduction and thesis topics overview (10 minutes)
  - Overview of thesis title in relation to topics
  - Summary of the topics completed so far
  - Focus in on the topics of this review - safer statistics with
    semantic vectors (thesis in a thesis)
  - Obsession with time - \[Calendrical Calculations?\]
  - Clocks of the world - PhD travel privilege and a pleasure
    - Astronomical clocks - sundials, water clocks, hourglasses,
      pendulum clocks, atomic clocks
    - Civil clocks - calendars, analog clocks, digital clocks,
      fireworks?
    - Garden clocks
  - *When* do I begin?
- In-depth presentation about mixtime and ggtime (30 minutes)
  - History of time in forecasting and visualisation for R (forecast
    meets ggplot2), then tsibble and feasts, now mixtime and ggtime.
  - What’s lacking with existing temporal data structures
  - Design goals of mixtime (for mixed granularity analysis)
  - Theoretical underpinnings of mixtime
  - Demonstration of mixtime vectors
    - Calendars and time units - civil and astronomical time
    - Linear time, cyclical time, durations, and intervals
    - Continuous and discrete time
    - Arithmetic and comparisons
    - Floor/round/ceiling time
    - Sequences
    - Time formatting (the hardest part!)
  - The hero of the story - vecvec and the vectorverse
  - Mixed temporal granularity data structures
  - Applications of mixtime:
    - Australian CPI (quarterly -\> monthly)
    - Temporal hierarchies (`tsibble::aggregate_index()`)
    - Cross-temporal hierarchies (`tsibble::aggregate_index()` and
      `tsibble::aggregate_key()`)
  - Overview of ggtime
    - `scale_*_mixtime()`
    - `coord_loop()` / `coord_calendar()`
    - `geom_time_line()`
    - `position_time_civil()` / `position_time_absolute()`
  - Future work
    - Rework `ggtime` for new `mixtime` design
    - Rebase `distributional` on `vecvec`
- Extra-curricular contributions (5 minutes)
  - ACEFA
  - Forecasting for social good - AFRICAST and Morrocco
  - R Journal technical editor
  - IIF-OSF workshop
  - IJF-OSF special section
  - NUMBAT Hackathon
  - WOMBAT
- Timeline of PhD progression and plans (5 minutes)
  - mixtime polish and submit paper
  - ggtime paper rewrite
  - distributional paper submit

### Format

45 minute presentation, followed by 15 minutes Q&A discussion.
