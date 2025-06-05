# Configuring population data for CHAP

This guide is intended for implementors preparing to use CHAP - a solution for running machine learning models directly within DHIS2. CHAP works together with the **Modeling app**, which allows users to select covariates and import data into CHAP for analysis.

Currently, population data can be interpolated automatically by the models, but this feature is planned for deprecation. Going forward, users should ensure population data is properly structured and imported to enable accurate and reliable model results.

## Summary

1. **Collect at the lowest org unit level**  
   - DHIS2 can aggregate data upward, but not disaggregate downward.

2. **Create a dedicated population data element**  
   - Name it clearly, e.g., `Population`.
   - Set aggregation type to: `Average (sum in org unit hierarchy)`  
     This ensures:
     - The same value appears across all periods.
     - Compatibility with all period types.

3. **Use a yearly dataset**  
   - Add the population data element to a yearly dataset.
   - Assign it to all relevant org units (typically all except facilities).
   - Ensure data is imported or collected for each relevant org unit.

## Why Proper Population Configuration Matters

- CHAP uses population as a **core covariate** in many of its models.
- Improperly configured population data may lead to misleading analytics or model inaccuracies.

## Best practices for population data in DHIS2

### 1. Collect at the lowest org unit level
- Population should be collected at the **lowest possible level** in the organisation unit hierarchy.
- DHIS2 supports automatic aggregation upward, but not disaggregation downward.
  - If importing population data for multiple levels, be sure to configure the aggregation level on the data element carefully to prevent double counting.

### 2. Create a population data element
- Create a dedicated data element named something like `Population`.
- Set the aggregation type to:  
  **`Average (sum in org unit hierarchy)`**  
  This ensures:
  - The data can be used across all period types.
  - A constant value is shown across periods.  
    Example: If the yearly population is 1,000,000, that same value will appear in each month or quarter for that year.

### 3. Use a yearly dataset
- Add the population data element to a **yearly dataset**.
- Assign this dataset to the organisation units that will be used in CHAP—typically all levels except facilities.
- Ensure that population data is collected or imported for each relevant org unit in the dataset.

---

## If you have already imported a monthly value for January

There is a quick hack to get around having to import data again. This hack works if you have a monthly data set where you have imported population for January, and want to use that data for all consecutive weeks / months.

1. Create a new indicator in the maintenance app
- Go to the maintenance app and open the indicator list

2. Create a new indicator
- Give it a proper name, short name and code
- Set the indicator type to 1
    - You might have to create a new Indicator type with Factor = 1

3. Set the numerator / denominator 
- Numerator should be `{dataElementId}.yearToDate()`
    - Switch out dataElementId with the correct id of your population data element id.
- Denominator should be `1`

