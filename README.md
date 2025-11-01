# Ostrom Spot Prices

[![hacs_badge](https://img.shields.io/badge/HACS-Custom-orange.svg)](https://github.com/hacs/integration)

This Home Assistant custom integration retrieves dynamic (hourly or 15-minute) electricity spot prices directly from the official [Ostrom API](https://ostrom.de/).

The primary goal of this integration is to provide the live price data needed for the **Home Assistant Energy Dashboard**, allowing you to accurately track your electricity costs based on your actual consumption and the dynamic hourly prices.

---

## ⚠️ Beta Version

This integration is functional but currently in a beta state. It has been tested and works, but there may be bugs or future changes. Please open an [Issue](https://github.com/code-chicken/ha-ostrom-spot/issues) if you find any problems.

## Key Features

* Fetches current and future electricity prices (the real end-customer price: spot price + taxes & levies) for your specific postal code.
* Creates a `sensor.current_price` (in `EUR/kWh`) that updates its value in sync with the price intervals.
* **Enables the Home Assistant Energy Dashboard** for accurate, dynamic cost tracking.
* Provides a pre-calculated 24-hour "sliding window" of prices in the `chart_data` attribute, perfect for advanced charts.
* Provides the calculated window size (`chart_span_hours`) and offset (`chart_offset_hours`) as attributes for use with `card-templater`.

## Installation (HACS)

This integration is designed to be installed via the [Home Assistant Community Store (HACS)](https://hacs.xyz/).

1.  Ensure HACS is installed in your Home Assistant.
2.  **Add as a Custom Repository (during Beta):**
    * Go to HACS > Integrations.
    * Click the three dots (...) in the top right corner and select "Custom repositories".
    * In the "Repository" field, paste this URL: `https://github.com/code-chicken/ha-ostrom-spot`
    * Select "Integration" as the category.
    * Click "Add".
3.  The "Ostrom Spot Prices" integration will now appear. Click "Install" and follow the prompts.
4.  **Restart Home Assistant** (This is a required step).

## Configuration

### Step 1: Get Ostrom API Credentials

This integration requires a **Client ID** and a **Client Secret** from Ostrom to access your account data.

1.  Log in to your Ostrom customer portal.
2.  Navigate to the API section to generate your credentials.
3.  If you cannot find this section, you may need to contact Ostrom support to request API access.

### Step 2: Add Integration in Home Assistant

1.  Go to **Settings > Devices & Services**.
2.  Click **"Add Integration"** (bottom right) and search for **"Ostrom Spot Prices"**.
3.  A configuration dialog will appear. Enter the following:
    * **Client ID:** Your API Client ID from the Ostrom portal.
    * **Client Secret:** Your API Client Secret from the Ostrom portal.
    * **Postal Code:** Your 5-digit German postal code (e.g., 10115). This is required for the API to calculate correct grid fees and taxes.
4.  Click "Submit". The integration will test the credentials and set up your new `sensor.current_price`.

## Usage: Tracking Your Costs

The easiest and most robust method to track your costs is using the built-in Home Assistant Energy Dashboard.

1.  Go to **Settings > Dashboards > Energy**.
2.  Find the **Electricity grid** card.
3.  Under **Electricity consumption**, click `+ Add Consumption` and select your main energy import sensor (e.g., `sensor.stromnetz_importierte_energie`). This must be a `total_increasing` sensor.
4.  Under **Costs**, select **"Use an entity with the current price"** and choose `sensor.current_price` from the dropdown.

That's it! Home Assistant will now automatically multiply your consumption (kWh) from every hour (or 15-min interval) by the price that was valid during that interval (`sensor.current_price`).

---

## Example: 24-Hour "Sliding Window" Chart (Advanced)

This integration provides a `chart_data` attribute that is pre-calculated by the Python backend to show an intelligent 24-hour "sliding window" (maximizing future prices while always keeping the current hour visible).

To display this advanced chart, you need **two** additional HACS components:
1.  **[ApexCharts-Card](https://github.com/RomRider/apexcharts-card)** (for the chart itself)
2.  **[Card-Templater](https://github.com/gadgetchnnel/lovelace-card-templater)** (to enable dynamic `span` and `offset`)

Once both are installed via HACS, add a new card with the following YAML:

> **Note:** You *must* update the `entity_id` (`sensor.ostrom_ZIP_current_price`) in the YAML to match the entity ID of *your* Ostrom sensor.

```yaml
type: custom:card-templater
card:
  type: custom:apexcharts-card
  header:
    title: Ostrom Spot Prices
  graph_span_template: "{{ state_attr('sensor.ostrom_ZIP_current_price', 'chart_span_hours') - 1 }}h"
  span:
    start: hour
    offset_template: >-
      -{{ state_attr('sensor.ostrom_ZIP_current_price', 'chart_offset_hours')
      }}h
  apex_config:
    plotOptions:
      bar:
        colors:
          ranges:
            - from: 0
              to: 0.15
              color: "#2ecc71"
            - from: 0.15
              to: 0.2
              color: "#a6d96a"
            - from: 0.2
              to: 0.25
              color: "#ffff99"
            - from: 0.25
              to: 0.3
              color: "#fdae61"
            - from: 0.3
              to: 0.35
              color: "#f46d43"
            - from: 0.35
              to: 1
              color: "#d73027"
    xaxis:
      type: datetime
      labels:
        datetimeFormatter:
          hour: HH:mm
          day: dd MMM
    yaxis:
    - min: ~0.15
      max: ~0.40
      decimals: 2
  series:
    - entity: sensor.ostrom_ZIP_current_price
      attribute: chart_data
      float_precision: 3
      type: column
      name: Price
      data_generator: |
        const prices = entity.attributes.chart_data;
        if (prices && Object.keys(prices).length > 0) {
          return Object.entries(prices).map(([timestamp, value]) => {
            const date = new Date(timestamp);
            return [date, value];
          });
        }
        // Prevents 'yRatio' crash on load
        return [[new Date().getTime(), 0.0001]];
entities:
  - sensor.ostrom_ZIP_current_price
```  