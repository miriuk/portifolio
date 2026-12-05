# Live colony

Updated 2026-12-05 05:36 UTC by the nightly job.
Paper trading on Nasdaq's daily bars, mirrored to a Trading 212 practice account.
Read `colony.db` with the dashboard:

```
CRYPTOARENA_DB_URL=https://raw.githubusercontent.com/miriuk/portifolio/colony-live-stocks/colony.db
```

```json
{
  "day": 52,
  "hour": 0,
  "started_at": "2026-09-24T00:00:00+00:00",
  "last_candle": "2026-12-04T00:00:00+00:00",
  "alive": 9,
  "population": 9,
  "interns": 0,
  "colony_equity": 1234.1425,
  "invested": 589.3027,
  "senior": "meanrev-1",
  "prices": {
    "SPY": 728.08,
    "QQQ": 654.41,
    "AAPL": 345.87,
    "MSFT": 450.0,
    "NVDA": 138.81,
    "AMZN": 254.52
  },
  "sentiment": null,
  "signals": {},
  "sources": [
    {
      "handle": "sec-form4",
      "label": "SEC Form 4 \u00b7 insider purchases",
      "url": "https://www.sec.gov/cgi-bin/browse-edgar?action=getcurrent&type=4",
      "trust": 0.25,
      "prior": 0.25,
      "horizon_days": 30,
      "calls": 0,
      "resolved": 0,
      "hits": 0,
      "hit_rate": null,
      "avg_outcome": null,
      "active": []
    }
  ],
  "readiness": {},
  "desk": {
    "symbol_cap": 0.35,
    "gross_cap": 0.0,
    "vetoes": 0,
    "clipped": 0,
    "exposure": {
      "AAPL": 0.1903,
      "AMZN": 0.1357,
      "SPY": 0.0557,
      "QQQ": 0.0522,
      "MSFT": 0.0259,
      "NVDA": 0.0176
    },
    "holders": {
      "AAPL": 5,
      "AMZN": 3,
      "MSFT": 1,
      "NVDA": 1,
      "SPY": 1,
      "QQQ": 1
    },
    "pm": {
      "since_day": 6,
      "capital": 1322.01,
      "equity": 1232.2621,
      "return": -0.067887,
      "colony_return": -0.065763,
      "consensus": 0.0,
      "band": 0.02,
      "fees": 1.1937,
      "weights": {
        "AAPL": 0.1903,
        "MSFT": 0.0259,
        "NVDA": 0.0218,
        "QQQ": 0.0699,
        "SPY": 0.0558,
        "AMZN": 0.1358
      },
      "targets": {
        "AAPL": 0.1903,
        "AMZN": 0.1357,
        "MSFT": 0.0259,
        "NVDA": 0.0176,
        "SPY": 0.0557,
        "QQQ": 0.0522
      },
      "fills": [
        {
          "ts": 1793664000,
          "symbol": "SPY",
          "side": "sell",
          "quantity": 0.04650415369401171,
          "price": 753.365246175423,
          "fee": 0.017517306597934417
        },
        {
          "ts": 1793923200,
          "symbol": "MSFT",
          "side": "buy",
          "quantity": 0.1291844866256528,
          "price": 531.0846036524252,
          "fee": 0.03432110649205945
        },
        {
          "ts": 1794182400,
          "symbol": "AMZN",
          "side": "buy",
          "quantity": 0.50467353214223,
          "price": 267.084461732861,
          "fee": 0.06742894381342131
        },
        {
          "ts": 1794355200,
          "symbol": "AAPL",
          "side": "buy",
          "quantity": 0.19105306557487728,
          "price": 356.2394362738078,
          "fee": 0.03404734186031872
        },
        {
          "ts": 1794873600,
          "symbol": "MSFT",
          "side": "sell",
          "quantity": 0.07114991468814676,
          "price": 505.77046642887615,
          "fee": 0.017992762769099366
        },
        {
          "ts": 1795132800,
          "symbol": "AMZN",
          "side": "sell",
          "quantity": 0.24831875112361226,
          "price": 246.6613305188312,
          "fee": 0.030625316772462354
        },
        {
          "ts": 1795132800,
          "symbol": "MSFT",
          "side": "sell",
          "quantity": 0.17502700828613144,
          "price": 484.17636121950034,
          "fee": 0.04237196999355723
        },
        {
          "ts": 1796083200,
          "symbol": "AMZN",
          "side": "buy",
          "quantity": 0.2588123106832573,
          "price": 262.6622219376777,
          "fee": 0.03400711185036965
        },
        {
          "ts": 1796342400,
          "symbol": "AAPL",
          "side": "sell",
          "quantity": 0.19251712785841682,
          "price": 345.40861795639063,
          "fee": 0.03324853753325475
        },
        {
          "ts": 1796342400,
          "symbol": "MSFT",
          "side": "sell",
          "quantity": 0.12937009208276243,
          "price": 449.7633870954917,
          "fee": 0.02909296540199944
        }
      ]
    }
  },
  "go_live": {
    "since": 1791936000,
    "days": 37,
    "criteria": [
      {
        "key": "time",
        "label": "tempo sob as mesmas regras",
        "met": false,
        "value": "37 de 126 preg\u00f5es (ideal 252)"
      },
      {
        "key": "return",
        "label": "\u00e0 frente de segurar SPY",
        "met": false,
        "value": "col\u00f4nia -7.12% contra SPY -6.42%"
      },
      {
        "key": "fall",
        "label": "queda m\u00e1xima n\u00e3o pior que a de SPY",
        "met": true,
        "value": "col\u00f4nia 7.6% contra SPY 11.3%"
      },
      {
        "key": "mirror",
        "label": "conta Practice acompanhando, sem incidente",
        "met": true,
        "value": "38 noites do espelho (38 medidas), 0 com ordem falhada ou sem resposta, 1.0% do que a noite anterior mirou faltando em m\u00e9dia, 23% da carteira s\u00f3 no papel (fora da lista da corretora)"
      }
    ],
    "met": 2,
    "of": 4,
    "ready": false,
    "colony_return": -0.07115449167235777,
    "benchmark_return": -0.06417655300060399,
    "fingerprint": "4f7f979807693a81",
    "rules_day": 15
  },
  "agents": [
    {
      "id": "momentum-1",
      "name": "Rita Rush",
      "title": "Trader de momentum (tiro curto)",
      "gen": 0,
      "budget": 146.89,
      "equity": 137.2257,
      "streak": 0,
      "misses": 43,
      "immune_until": 55
    },
    {
      "id": "momentum-2",
      "name": "Marco Maratona",
      "title": "Trader de momentum (f\u00f4lego longo)",
      "gen": 0,
      "budget": 146.89,
      "equity": 142.8128,
      "streak": 0,
      "misses": 13,
      "immune_until": 35
    },
    {
      "id": "meanrev-1",
      "name": "Bea Bounce",
      "title": "Ca\u00e7adora de quedas",
      "gen": 0,
      "budget": 146.89,
      "equity": 148.949,
      "streak": 0,
      "misses": 6,
      "immune_until": 25
    },
    {
      "id": "meanrev-2",
      "name": "Theo Paci\u00eancia",
      "title": "Contrarian profundo",
      "gen": 0,
      "budget": 146.89,
      "equity": 146.5081,
      "streak": 0,
      "misses": 51,
      "immune_until": 0
    },
    {
      "id": "breakout-1",
      "name": "Nina Fa\u00edsca",
      "title": "Ca\u00e7adora de rompimentos",
      "gen": 0,
      "budget": 146.89,
      "equity": 125.7341,
      "streak": 0,
      "misses": 39,
      "immune_until": 35
    },
    {
      "id": "regime-1",
      "name": "Otto Clima",
      "title": "Estrategista de regime",
      "gen": 0,
      "budget": 146.89,
      "equity": 125.3207,
      "streak": 0,
      "misses": 37,
      "immune_until": 15
    },
    {
      "id": "voltarget-1",
      "name": "Vera Calma",
      "title": "Gestora de volatilidade",
      "gen": 0,
      "budget": 146.89,
      "equity": 141.1596,
      "streak": 0,
      "misses": 37,
      "immune_until": 25
    },
    {
      "id": "trend-1",
      "name": "Tom\u00e1s B\u00fassola",
      "title": "Seguidor de tend\u00eancia",
      "gen": 0,
      "budget": 146.89,
      "equity": 133.0037,
      "streak": 0,
      "misses": 37,
      "immune_until": 35
    },
    {
      "id": "index-1",
      "name": "In\u00eas \u00cdndice",
      "title": "Investidora passiva",
      "gen": 0,
      "budget": 146.89,
      "equity": 133.4286,
      "streak": 0,
      "misses": 39,
      "immune_until": 55
    }
  ],
  "chief": {
    "day": 51,
    "headline": "1 decis\u00e3o(\u00f5es) para voc\u00ea: A col\u00f4nia caiu 6.6% desde a funda\u00e7\u00e3o",
    "lines": [
      "Col\u00f4nia $1,234.14 (-6.65% desde a funda\u00e7\u00e3o, 51 dias); segurar SPY no mesmo per\u00edodo: -5.10%.",
      "Hoje a mesa vendeu AAPL (1\u00d7 $66.31), vendeu MSFT (1\u00d7 $58.40).",
      "O livro do PM (desde o dia 6): -6.79%, a col\u00f4nia no mesmo per\u00edodo -6.58%.",
      "Prontid\u00e3o para dinheiro real: 2 de 4 crit\u00e9rios. \u274c tempo sob as mesmas regras: 37 de 126 preg\u00f5es (ideal 252); \u274c \u00e0 frente de segurar SPY: col\u00f4nia -7.12% contra SPY -6.42%; \u2705 queda m\u00e1xima n\u00e3o pior que a de SPY: col\u00f4nia 7.6% contra SPY 11.3%; \u2705 conta Practice acompanhando, sem incidente: 38 noites do espelho (38 medidas), 0 com ordem falhada ou sem resposta, 1.0% do que a noite anterior mirou faltando em m\u00e9dia, 23% da carteira s\u00f3 no papel (fora da lista da corretora)."
    ],
    "decisions": [
      {
        "key": "drawdown",
        "title": "A col\u00f4nia caiu 6.6% desde a funda\u00e7\u00e3o",
        "body": "Patrim\u00f4nio $1,234.14 contra $1,322.01 na funda\u00e7\u00e3o (-6.65%; o limite \u00e9 5%). Segurar SPY no mesmo per\u00edodo: -5.10%.\n\nOp\u00e7\u00f5es: seguir, pausar o andar, ou reduzir o tamanho (refundar menor)."
      }
    ],
    "colony_return": -0.06646507968926096,
    "hold_return": -0.05096587502281069,
    "benchmark": "SPY",
    "bench_start": {
      "symbol": "SPY",
      "ts": 1790208000,
      "price": 767.18
    },
    "readiness": {
      "since": 1791936000,
      "days": 37,
      "criteria": [
        {
          "key": "time",
          "label": "tempo sob as mesmas regras",
          "met": false,
          "value": "37 de 126 preg\u00f5es (ideal 252)"
        },
        {
          "key": "return",
          "label": "\u00e0 frente de segurar SPY",
          "met": false,
          "value": "col\u00f4nia -7.12% contra SPY -6.42%"
        },
        {
          "key": "fall",
          "label": "queda m\u00e1xima n\u00e3o pior que a de SPY",
          "met": true,
          "value": "col\u00f4nia 7.6% contra SPY 11.3%"
        },
        {
          "key": "mirror",
          "label": "conta Practice acompanhando, sem incidente",
          "met": true,
          "value": "38 noites do espelho (38 medidas), 0 com ordem falhada ou sem resposta, 1.0% do que a noite anterior mirou faltando em m\u00e9dia, 23% da carteira s\u00f3 no papel (fora da lista da corretora)"
        }
      ],
      "met": 2,
      "of": 4,
      "ready": false,
      "colony_return": -0.07115449167235777,
      "benchmark_return": -0.06417655300060399,
      "fingerprint": "4f7f979807693a81",
      "rules_day": 15
    }
  }
}
```
