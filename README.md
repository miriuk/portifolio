# Live colony

Updated 2026-12-12 05:38 UTC by the nightly job.
Paper trading on Nasdaq's daily bars, mirrored to a Trading 212 practice account.
Read `colony.db` with the dashboard:

```
CRYPTOARENA_DB_URL=https://raw.githubusercontent.com/miriuk/portifolio/colony-live-stocks/colony.db
```

```json
{
  "day": 57,
  "hour": 0,
  "started_at": "2026-09-24T00:00:00+00:00",
  "last_candle": "2026-12-11T00:00:00+00:00",
  "alive": 9,
  "population": 9,
  "interns": 0,
  "colony_equity": 1222.0027,
  "invested": 385.7105,
  "senior": "meanrev-1",
  "prices": {
    "SPY": 705.29,
    "QQQ": 640.57,
    "AAPL": 338.65,
    "MSFT": 439.91,
    "NVDA": 127.53,
    "AMZN": 252.39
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
      "AAPL": 0.131,
      "SPY": 0.0545,
      "QQQ": 0.0517,
      "AMZN": 0.0365,
      "MSFT": 0.0256,
      "NVDA": 0.0163
    },
    "holders": {
      "AAPL": 4,
      "MSFT": 1,
      "NVDA": 1,
      "AMZN": 2,
      "SPY": 1,
      "QQQ": 1
    },
    "pm": {
      "since_day": 6,
      "capital": 1322.01,
      "equity": 1219.5819,
      "return": -0.077479,
      "colony_return": -0.074953,
      "consensus": 0.0,
      "band": 0.02,
      "fees": 1.2896,
      "weights": {
        "AAPL": 0.131,
        "MSFT": 0.0256,
        "NVDA": 0.0203,
        "QQQ": 0.0692,
        "SPY": 0.0547,
        "AMZN": 0.0365
      },
      "targets": {
        "AAPL": 0.131,
        "MSFT": 0.0256,
        "NVDA": 0.0163,
        "AMZN": 0.0365,
        "SPY": 0.0545,
        "QQQ": 0.0517
      },
      "fills": [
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
        },
        {
          "ts": 1796601600,
          "symbol": "AMZN",
          "side": "sell",
          "quantity": 0.2578212584896554,
          "price": 255.05881693509033,
          "fee": 0.03287979258554381
        },
        {
          "ts": 1796860800,
          "symbol": "AAPL",
          "side": "sell",
          "quantity": 0.20619966491489108,
          "price": 341.1489814978506,
          "fee": 0.03517240283545659
        },
        {
          "ts": 1796860800,
          "symbol": "AMZN",
          "side": "sell",
          "quantity": 0.22322327887118823,
          "price": 249.64958704913155,
          "fee": 0.02786379969497264
        }
      ]
    }
  },
  "go_live": {
    "since": 1791936000,
    "days": 42,
    "criteria": [
      {
        "key": "time",
        "label": "tempo sob as mesmas regras",
        "met": false,
        "value": "42 de 126 preg\u00f5es (ideal 252)"
      },
      {
        "key": "return",
        "label": "\u00e0 frente de segurar SPY",
        "met": true,
        "value": "col\u00f4nia -8.03% contra SPY -9.35%"
      },
      {
        "key": "fall",
        "label": "queda m\u00e1xima n\u00e3o pior que a de SPY",
        "met": true,
        "value": "col\u00f4nia 8.0% contra SPY 11.3%"
      },
      {
        "key": "mirror",
        "label": "conta Practice acompanhando, sem incidente",
        "met": true,
        "value": "43 noites do espelho (43 medidas), 0 com ordem falhada ou sem resposta, 1.1% do que a noite anterior mirou faltando em m\u00e9dia, 34% da carteira s\u00f3 no papel (fora da lista da corretora)"
      }
    ],
    "met": 3,
    "of": 4,
    "ready": false,
    "colony_return": -0.08029120004435542,
    "benchmark_return": -0.09346923561393816,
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
      "equity": 136.3449,
      "streak": 0,
      "misses": 48,
      "immune_until": 55
    },
    {
      "id": "momentum-2",
      "name": "Marco Maratona",
      "title": "Trader de momentum (f\u00f4lego longo)",
      "gen": 0,
      "budget": 146.89,
      "equity": 141.2663,
      "streak": 0,
      "misses": 18,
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
      "misses": 11,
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
      "misses": 56,
      "immune_until": 0
    },
    {
      "id": "breakout-1",
      "name": "Nina Fa\u00edsca",
      "title": "Ca\u00e7adora de rompimentos",
      "gen": 0,
      "budget": 146.89,
      "equity": 122.2033,
      "streak": 0,
      "misses": 44,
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
      "misses": 42,
      "immune_until": 15
    },
    {
      "id": "voltarget-1",
      "name": "Vera Calma",
      "title": "Gestora de volatilidade",
      "gen": 0,
      "budget": 146.89,
      "equity": 140.5671,
      "streak": 0,
      "misses": 42,
      "immune_until": 25
    },
    {
      "id": "trend-1",
      "name": "Tom\u00e1s B\u00fassola",
      "title": "Seguidor de tend\u00eancia",
      "gen": 0,
      "budget": 146.89,
      "equity": 130.9307,
      "streak": 0,
      "misses": 42,
      "immune_until": 35
    },
    {
      "id": "index-1",
      "name": "In\u00eas \u00cdndice",
      "title": "Investidora passiva",
      "gen": 0,
      "budget": 146.89,
      "equity": 129.9125,
      "streak": 0,
      "misses": 44,
      "immune_until": 55
    }
  ],
  "chief": {
    "day": 56,
    "headline": "1 decis\u00e3o(\u00f5es) para voc\u00ea: A col\u00f4nia caiu 7.6% desde a funda\u00e7\u00e3o",
    "lines": [
      "Col\u00f4nia $1,222.00 (-7.56% desde a funda\u00e7\u00e3o, 56 dias); segurar SPY no mesmo per\u00edodo: -8.07%.",
      "Hoje ningu\u00e9m operou.",
      "O livro do PM (desde o dia 6): -7.75%, a col\u00f4nia no mesmo per\u00edodo -7.50%.",
      "Prontid\u00e3o para dinheiro real: 3 de 4 crit\u00e9rios. \u274c tempo sob as mesmas regras: 42 de 126 preg\u00f5es (ideal 252); \u2705 \u00e0 frente de segurar SPY: col\u00f4nia -8.03% contra SPY -9.35%; \u2705 queda m\u00e1xima n\u00e3o pior que a de SPY: col\u00f4nia 8.0% contra SPY 11.3%; \u2705 conta Practice acompanhando, sem incidente: 43 noites do espelho (43 medidas), 0 com ordem falhada ou sem resposta, 1.1% do que a noite anterior mirou faltando em m\u00e9dia, 34% da carteira s\u00f3 no papel (fora da lista da corretora)."
    ],
    "decisions": [
      {
        "key": "drawdown",
        "title": "A col\u00f4nia caiu 7.6% desde a funda\u00e7\u00e3o",
        "body": "Patrim\u00f4nio $1,222.00 contra $1,322.01 na funda\u00e7\u00e3o (-7.56%; o limite \u00e9 5%). Segurar SPY no mesmo per\u00edodo: -8.07%.\n\nOp\u00e7\u00f5es: seguir, pausar o andar, ou reduzir o tamanho (refundar menor)."
      }
    ],
    "colony_return": -0.07564791491743617,
    "hold_return": -0.08067207174326751,
    "benchmark": "SPY",
    "bench_start": {
      "symbol": "SPY",
      "ts": 1790208000,
      "price": 767.18
    },
    "readiness": {
      "since": 1791936000,
      "days": 42,
      "criteria": [
        {
          "key": "time",
          "label": "tempo sob as mesmas regras",
          "met": false,
          "value": "42 de 126 preg\u00f5es (ideal 252)"
        },
        {
          "key": "return",
          "label": "\u00e0 frente de segurar SPY",
          "met": true,
          "value": "col\u00f4nia -8.03% contra SPY -9.35%"
        },
        {
          "key": "fall",
          "label": "queda m\u00e1xima n\u00e3o pior que a de SPY",
          "met": true,
          "value": "col\u00f4nia 8.0% contra SPY 11.3%"
        },
        {
          "key": "mirror",
          "label": "conta Practice acompanhando, sem incidente",
          "met": true,
          "value": "43 noites do espelho (43 medidas), 0 com ordem falhada ou sem resposta, 1.1% do que a noite anterior mirou faltando em m\u00e9dia, 34% da carteira s\u00f3 no papel (fora da lista da corretora)"
        }
      ],
      "met": 3,
      "of": 4,
      "ready": false,
      "colony_return": -0.08029120004435542,
      "benchmark_return": -0.09346923561393816,
      "fingerprint": "4f7f979807693a81",
      "rules_day": 15
    }
  }
}
```
