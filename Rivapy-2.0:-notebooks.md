Subject to approval.  
Notebooks to be updated after the release of rivapy2.0.

| Hierarchy | Subfolder | File | Functional with Rivapy2.0 [Y/N] | Notes |
|------------|------------|------|----------------------------------|--------|
| notebooks_draft | instruments | American_plain_vanilla_option_pricing | N | DiscountCurve plotting function needs update. AmericanPdePricing Data class not available. |
|  |  | Bondsv2 | N | To be deleted? |
|  |  | Bonds | N | Requires classes `ZeroCouponBondSpecification`, `PlainVanillaCouponBondSpecification` which do not exist anymore. Other infrastructure changes to bonds make the notebook fail. |
|  |  | Creditdefaultswap | Y | Formerly `Creditdefaultswap_with_rivapy`. |
|  |  | Deposits_fras_pyvacon | N | Version imported from pyvacon using pyvacon’s instrument specification. |
|  |  | European_plain_vanilla_option_pricing | N | Needs amendments to DiscountCurve plotting; some instruments (e.g., `EuropeanVanillaSpecification`) are still partially pyvacon dependent; `Black76PricingData` does not work. |
|  |  | gas_storage | Y |  |
|  |  | Green_ppa | N | The `PowerPriceForwardCurve` in `curves.py` seems to be commented out. |
|  |  | Introduction_to_european_plain_vanilla_option | Y |  |
|  |  | ir_swap_rivapy | Y | Needs amendments to reflect changes in pricing and cleanup. |
|  |  | Swaptions_caps | N | Completely dependent on pyvacon. |
|  | marketdata | Bootstrap_hazard_rates | N | `DatedCurve` no longer in `rivapy.marketdata`? `SurvivalCurve` only in pyvacon. `Rivapy.tools.enums` was needed. |
|  |  | Equity_volatilities | N | Needs editing to the Dash segment; `mkt_data` is pyvacon dependent. |
|  |  | Price_forward_curves_energy | N | PFC shifter has changed; Scheduler has changed (which it relies on). |
|  |  | yieldcurve_parametrizations | N | `PlainVanillaCouponBond` does not exist anymore. |
|  | models | Calibration_residual_demand_model | N | Requires data. |
|  |  | Entsoe_data | N | Requires setup with `entsoe` package – contact developer for API key. |
|  |  | residual_demand_forward_model_new | N | Requires TensorFlow; pricing result undefined; use `GreenPPADeepHedgingPricer.price` instead of `price` in the code. |
|  |  | Residual_demand_model.ipynb | N | Fails to run due to dependence on `entsoe` notebook. |
|  |  | Sabr_volatility_model.ipynb | N | Dependence on `pyvacon.mkt_data` module. |
|  |  | stoch_local_vol.py | N | Dependence on `pyvacon.mkt_data` module. |
|  | tools | datetime_grid | N | Issue with `dt_grid` from `datetime_grid` — changes made? |
|  |  | Daycounter_rollconventions... | Y |  |
| Docs/source/notebooks | instruments | Deposits_fras | Y |  |
|  |  | Repurchase_agreement | Y |  |
|  | marketdata | Discount_curves | N | Needs amendments to the plotting method. Also enums → `tools.enums`. |
|  | models | Lucia_schwartz | Y |  |
|  |  | Orenstein_uhlenbeck | N | Missing timegrid definition/import. |
|  |  | Powerprice_wind_model | Y | Worked when changing import from `rivapy.models.residual_demand` to `rivapy.models.residual_demand_fwd_model`. |
|  |  | Residual_demand... | Y |  |
|  |  | Windpower_forecast_model | Y |  |
|  |  | ir_swap_rivapy | Y | Needs amendments to reflect changes in pricing and cleanup. |
|  | pricing | Green_ppa_deep_hedging | N | `TypeError`: `GreenPPADeepHedgingPricer.price()` got multiple values for argument `initial_forecasts`. |
|  |  | Green_ppa_expected_value | N | `simpleSchedule`, `powerPriceForwardCurve` don’t exist. |
|  | tools | Daycounter | N | Changes to `Schedule` have led to inconsistencies. |
