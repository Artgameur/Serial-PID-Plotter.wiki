# Test Bench and Report Pictures

The **Test bench** settings (Compare tab) save every test automatically and make pictures ready for a
report.

## Auto save

With **Auto save** on, each test that ends is saved in the **folder**:

- a **CSV file** of the test ([File Formats](File-Formats));
- a **picture** of the graphs (PNG).

Files are named `<date>_<time>_<test name>`, for example `20261116_140315_Kp 2.csv` and
`20261116_140315_Kp 2.png`. The default folder is `Documents\Serial Dashboard`; the folder button
changes it.

The **picture** buttons of the Plot and Compare tabs also save a picture there, at any time.

## Pictures

| Setting | What it does |
|---|---|
| Picture | **As on screen**, or **Report**: on white, with text and lines sized for a printed page |
| Format | width : height of the picture, ex: `16:8` |
| Page width | width of the picture on the page, in inches, ex: `6.5` |
| Resolution | pixels per inch, ex: `300` for a printed report |

The size in pixels comes from these: `16:8`, 6.5 in at 300 ppi gives 1950 x 975 pixels (shown under
the settings). Each side is 100 to 6000 pixels.

Pictures are drawn in the background: the app keeps receiving and plotting meanwhile.

## Notify

With **Notify** on, a Windows notification appears when a test or a chain **ends by itself**, so a
long test can run while you do something else. A test you stop with the Stop button does not notify.
In a chain, the notification comes once, when the whole chain ends.
