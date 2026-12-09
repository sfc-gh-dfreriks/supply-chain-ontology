# Supply Chain Ontology

A Snowflake Native App: the Supply Chain Ontology React app on Snowpark Container Services. It shows the
governed **Supply Chain** domain in Snowflake Business Ontology (21 concepts, 26 typed relationships and 25
representations) and everything built on it: the executive dashboard and operations pulse, the hurricane guided
demo, Scenario Studio with nine presets, the Ripple Map, Mitigation & Recovery inside real plant capacity, the
governed S/4HANA writeback, and the digital thread from component lot to the customers it reached.

**What is inside:** a snapshot of every page's data (the same snapshot as the public demo). The app reads no
tables, needs no warehouse and sends nothing out of the account. Ask Cortex shows the pre-computed answer for
each preset view, and Execute in S/4HANA shows a worked example; live questions, custom scenarios, the
writeback and the three Cortex Sense pages need the full deployment from the source repository. All plant,
supplier, customer and order data is synthetic.

## After installing

```sql
GRANT CREATE COMPUTE POOL, BIND SERVICE ENDPOINT ON ACCOUNT TO APPLICATION <app>;
CALL <app>.CORE.VERSION_INIT();      -- starts the service (about 2 minutes)
CALL <app>.CORE.APP_URL();           -- the web UI
CALL <app>.CORE.GET_SERVICE_STATUS();
CALL <app>.CORE.SUSPEND_SERVICE();   -- stop the compute pool when not in use
CALL <app>.CORE.RESUME_SERVICE();
```

Source and documentation: https://github.com/sfc-gh-dfreriks/supply-chain-ontology
Public demo: https://sfc-gh-dfreriks.github.io/supply-chain-ontology/
