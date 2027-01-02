# bloody-holiday-de

German public holidays by federal state for [Blood](https://github.com/anomalyco/blood).

Faithful Blood port of [`sprudel/holiday_de`](https://github.com/sprudel/holiday_de).

## Install

```sh
blood pkg add github:michaeladler/bloody-holiday-de@v0.1.0
```

## Usage

```blood
let holidays = bloody_holiday_de.GermanRegion.Bayern.holiday_dates_in_year(2026)
let easter = bloody_holiday_de.holiday_easter_sunday(2026)
```

## License

Licensed under the [Apache License, Version 2.0](LICENSE).

Port of [`sprudel/holiday_de`](https://github.com/sprudel/holiday_de), dual-licensed under Apache-2.0 or MIT; used here under Apache-2.0.
