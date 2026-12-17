# Live colony

Updated 2026-12-17 05:37 UTC by the nightly job.
Paper trading on Nasdaq's daily bars, mirrored to a Trading 212 practice account.
Read `colony.db` with the dashboard:

```
CRYPTOARENA_DB_URL=https://raw.githubusercontent.com/miriuk/portifolio/colony-live-stocks/colony.db
```

```json
{
  "day": 60,
  "hour": 0,
  "started_at": "2026-09-24T00:00:00+00:00",
  "last_candle": "2026-12-16T00:00:00+00:00",
  "alive": 9,
  "population": 9,
  "interns": 0,
  "colony_equity": 1213.2902,
  "invested": 262.4172,
  "senior": "meanrev-1",
  "prices": {
    "SPY": 696.15,
    "QQQ": 638.94,
    "AAPL": 326.57,
    "MSFT": 422.29,
    "NVDA": 123.28,
    "AMZN": 250.29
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
      "SPY": 0.0542,
      "QQQ": 0.0519,
      "AAPL": 0.0402,
      "AMZN": 0.0293,
      "MSFT": 0.0247,
      "NVDA": 0.0159
    },
    "holders": {
      "MSFT": 1,
      "NVDA": 1,
      "AMZN": 1,
      "AAPL": 2,
      "SPY": 1,
      "QQQ": 1
    },
    "pm": {
      "since_day": 6,
      "capital": 1322.01,
      "equity": 1210.5186,
      "return": -0.084335,
      "colony_return": -0.081548,
      "consensus": 0.0,
      "band": 0.02,
      "fees": 1.3425,
      "weights": {
        "AAPL": 0.0402,
        "MSFT": 0.0248,
        "NVDA": 0.0198,
        "QQQ": 0.0695,
        "SPY": 0.0544,
        "AMZN": 0.0365
      },
      "targets": {
        "MSFT": 0.0247,
        "NVDA": 0.0159,
        "AMZN": 0.0293,
        "AAPL": 0.0402,
        "SPY": 0.0542,
        "QQQ": 0.0519
      },
      "fills": [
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
        },
        {
          "ts": 1797292800,
          "symbol": "AAPL",
          "side": "sell",
          "quantity": 0.32277222066193384,
          "price": 327.2278040417153,
          "fee": 0.052810022486436285
        }
      ]
    }
  },
  "go_live": {
    "since": 1791936000,
    "days": 45,
    "criteria": [
      {
        "key": "time",
        "label": "tempo sob as mesmas regras",
        "met": false,
        "value": "45 de 126 preg\u00f5es (ideal 252)"
      },
      {
        "key": "return",
        "label": "\u00e0 frente de segurar SPY",
        "met": true,
        "value": "col\u00f4nia -8.68% contra SPY -10.52%"
      },
      {
        "key": "fall",
        "label": "queda m\u00e1xima n\u00e3o pior que a de SPY",
        "met": true,
        "value": "col\u00f4nia 8.9% contra SPY 11.5%"
      },
      {
        "key": "mirror",
        "label": "conta Practice acompanhando, sem incidente",
        "met": true,
        "value": "46 noites do espelho (46 medidas), 0 com ordem falhada ou sem resposta, 1.3% do que a noite anterior mirou faltando em m\u00e9dia, 49% da carteira s\u00f3 no papel (fora da lista da corretora)"
      }
    ],
    "met": 3,
    "of": 4,
    "ready": false,
    "colony_return": -0.0868484930439235,
    "benchmark_return": -0.10521715659181763,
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
      "misses": 51,
      "immune_until": 55
    },
    {
      "id": "momentum-2",
      "name": "Marco Maratona",
      "title": "Trader de momentum (f\u00f4lego longo)",
      "gen": 0,
      "budget": 146.89,
      "equity": 138.8418,
      "streak": 0,
      "misses": 21,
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
      "misses": 14,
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
      "misses": 59,
      "immune_until": 0
    },
    {
      "id": "breakout-1",
      "name": "Nina Fa\u00edsca",
      "title": "Ca\u00e7adora de rompimentos",
      "gen": 0,
      "budget": 146.89,
      "equity": 118.7425,
      "streak": 0,
      "misses": 47,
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
      "misses": 45,
      "immune_until": 15
    },
    {
      "id": "voltarget-1",
      "name": "Vera Calma",
      "title": "Gestora de volatilidade",
      "gen": 0,
      "budget": 146.89,
      "equity": 140.0277,
      "streak": 0,
      "misses": 45,
      "immune_until": 25
    },
    {
      "id": "trend-1",
      "name": "Tom\u00e1s B\u00fassola",
      "title": "Seguidor de tend\u00eancia",
      "gen": 0,
      "budget": 146.89,
      "equity": 129.6666,
      "streak": 0,
      "misses": 45,
      "immune_until": 35
    },
    {
      "id": "index-1",
      "name": "In\u00eas \u00cdndice",
      "title": "Investidora passiva",
      "gen": 0,
      "budget": 146.89,
      "equity": 128.8887,
      "streak": 0,
      "misses": 47,
      "immune_until": 55
    }
  ],
  "chief": {
    "day": 59,
    "headline": "1 decis\u00e3o(\u00f5es) para voc\u00ea: A col\u00f4nia caiu 8.2% desde a funda\u00e7\u00e3o",
    "lines": [
      "Col\u00f4nia $1,213.29 (-8.22% desde a funda\u00e7\u00e3o, 59 dias); segurar SPY no mesmo per\u00edodo: -9.26%.",
      "Hoje ningu\u00e9m operou.",
      "O livro do PM (desde o dia 6): -8.43%, a col\u00f4nia no mesmo per\u00edodo -8.15%.",
      "Prontid\u00e3o para dinheiro real: 3 de 4 crit\u00e9rios. \u274c tempo sob as mesmas regras: 45 de 126 preg\u00f5es (ideal 252); \u2705 \u00e0 frente de segurar SPY: col\u00f4nia -8.68% contra SPY -10.52%; \u2705 queda m\u00e1xima n\u00e3o pior que a de SPY: col\u00f4nia 8.9% contra SPY 11.5%; \u2705 conta Practice acompanhando, sem incidente: 46 noites do espelho (46 medidas), 0 com ordem falhada ou sem resposta, 1.3% do que a noite anterior mirou faltando em m\u00e9dia, 49% da carteira s\u00f3 no papel (fora da lista da corretora)."
    ],
    "decisions": [
      {
        "key": "drawdown",
        "title": "A col\u00f4nia caiu 8.2% desde a funda\u00e7\u00e3o",
        "body": "Patrim\u00f4nio $1,213.29 contra $1,322.01 na funda\u00e7\u00e3o (-8.22%; o limite \u00e9 5%). Segurar SPY no mesmo per\u00edodo: -9.26%.\n\nOp\u00e7\u00f5es: seguir, pausar o andar, ou reduzir o tamanho (refundar menor)."
      }
    ],
    "colony_return": -0.08223825840954291,
    "hold_return": -0.09258583383299879,
    "benchmark": "SPY",
    "bench_start": {
      "symbol": "SPY",
      "ts": 1790208000,
      "price": 767.18
    },
    "readiness": {
      "since": 1791936000,
      "days": 45,
      "criteria": [
        {
          "key": "time",
          "label": "tempo sob as mesmas regras",
          "met": false,
          "value": "45 de 126 preg\u00f5es (ideal 252)"
        },
        {
          "key": "return",
          "label": "\u00e0 frente de segurar SPY",
          "met": true,
          "value": "col\u00f4nia -8.68% contra SPY -10.52%"
        },
        {
          "key": "fall",
          "label": "queda m\u00e1xima n\u00e3o pior que a de SPY",
          "met": true,
          "value": "col\u00f4nia 8.9% contra SPY 11.5%"
        },
        {
          "key": "mirror",
          "label": "conta Practice acompanhando, sem incidente",
          "met": true,
          "value": "46 noites do espelho (46 medidas), 0 com ordem falhada ou sem resposta, 1.3% do que a noite anterior mirou faltando em m\u00e9dia, 49% da carteira s\u00f3 no papel (fora da lista da corretora)"
        }
      ],
      "met": 3,
      "of": 4,
      "ready": false,
      "colony_return": -0.0868484930439235,
      "benchmark_return": -0.10521715659181763,
      "fingerprint": "4f7f979807693a81",
      "rules_day": 15
    }
  }
}
```
