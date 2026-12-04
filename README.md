# Pinkman Fibo MA

Pinkman Fibo MA is a Pine Script v6 indicator by Kemal Çağlar Demirtaş (Pinkman Akademi, Kcaglarr on TradingView). It plots Fibonacci-length moving averages on charts of shares priced in Turkish lira. Select EMA, SMA, WMA, or VWMA and choose TRY (shown as TL), USD, EUR, or GBP for the calculation. [TradingView publication](https://tr.tradingview.com/script/ySbwbOyE/)

## Using the indicator

Add the published indicator to a lira-denominated chart in TradingView, or open the .pine file in this repository and paste its contents into the Pine Editor. Each of the ten lengths, from 5 through 377, has its own visibility and colour settings.

To see a 233-period USD-based EMA on a lira chart, choose EMA and USD in the settings and enable MA 233. For each bar, the script divides the selected price by that bar’s USD/TRY rate, calculates the EMA on the resulting dollar series, and multiplies the EMA by that bar’s USD/TRY rate to display it in lira. The currency calculation uses the chart’s timeframe.

## Türkçe kullanım

TL fiyatlanan bir BIST hissesinin grafiğini aç. Örneğin haftalık dolar bazlı 233 EMA için grafiği haftalığa al, ayarlarda EMA ve USD seç, MA 233 çizgisini aç. Diğer çizgilerin görünürlüğünü ayrı ayrı değiştirebilirsin. Grafikte gördüğün çizgi, dolar bazında hesaplanan ortalamanın her hafta o haftaki kurla TL’ye çevrilmiş karşılığıdır. VWMA seçeneği hacim verisi gerektirir.

## License

The source is distributed under the Mozilla Public License 2.0, TradingView’s default license for open-source script publications. See [LICENSE](LICENSE) and [TradingView’s publishing documentation](https://www.tradingview.com/pine-script-docs/writing/publishing/).
