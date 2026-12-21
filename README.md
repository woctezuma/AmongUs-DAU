# Among Us: DAU 👀

This repository contains a Jupyter notebook to compute the DAU of [Among Us][wikipedia] from the [CCU][ccu].

![Cover banner][cover-banner]

## Usage

Run [`AmongUs_DAU.ipynb`][notebook].
[![Open In Colab][colab-badge]][notebook]

To run it locally, install the dependencies with `pip install -r requirements.txt`, then open `AmongUs_DAU.ipynb` in your Jupyter environment of choice.
The notebook reads the committed `data/chart.csv`, so no manual download is needed.

## References

-   [a tweet][twitter] by Victoria Tran, with the actual DAU
-   Gamalytic, [A new way to estimate steam game sales][gamalytic23-ccu], January 2023
-   Gamalytic, [How to accurately estimate Steam game sales][gamalytic23-aggregate], May 2023
-   [`steam-reviews-to-sales`][review-to-sales]: study the relationship between review numbers and sales of games

<!-- Definitions -->

[wikipedia]: <https://en.wikipedia.org/wiki/Among_Us>
[ccu]: <https://steamdb.info/app/945360/graphs/>

[cover-banner]: <https://github.com/woctezuma/AmongUs-DAU/wiki/img/cover-banner.png>

[notebook]: <https://colab.research.google.com/github/woctezuma/AmongUs-DAU/blob/main/AmongUs_DAU.ipynb>
[colab-badge]: <https://colab.research.google.com/assets/colab-badge.svg>

[twitter]: <https://twitter.com/TheVTran/status/1399440751797293056>
[gamalytic23-ccu]: <https://gamalytic.com/blog/a-new-way-to-estimate-steam-games-sales>
[gamalytic23-aggregate]: <https://gamalytic.com/blog/how-to-accurately-estimate-steam-sales>

[review-to-sales]: <https://github.com/woctezuma/steam-reviews-to-sales>
