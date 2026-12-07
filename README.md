# Follow the Barrel

An interactive guide to how an oil refinery works. It follows one 42-gallon barrel of crude from the import dock to the export terminal, unit by unit.

It's a single self-contained `index.html`, with no build step or dependencies. The only thing it loads from outside is Google Fonts.

## What it does

- **Process flow diagram.** The whole refinery on one sheet, with stream widths sized by each unit's share of the barrel. Tap any unit to follow the barrel through it.
- **Five refinery designs:**
  - a Gulf Coast–style fuels refinery (FCC + coker)
  - a max-jet hydrocracking refinery
  - a refinery integrated with a steam cracker (jet + chemicals)
  - Thermal Crude to Chemicals (TC2C)
  - a refinery converted to renewable diesel and SAF (the Rodeo path)
- **Three crudes:** WTI (light, sweet), Arab Light (medium, sour) and Maya (heavy, sour). TC2C is disabled for Maya, since licensors quote it for light and medium crudes.
- **Three renewable feedstocks:** used cooking oil, tallow and soybean oil.
- **Step-through cards** for every unit. Each has:
  - an animated cutaway of the equipment
  - lab-style sample bottles showing what goes in and comes out
  - a plain-language summary and a catalyst line
  - technical detail on tap
  - live gallon flows and the unit's CO₂
- **Barrel ledger.** Where the 42 gallons end up, plus a comparison table of all four designs.
- **Emissions layer.** On-site CO₂ by unit, with four decarbonization levers that update the totals:
  - electrified furnaces
  - low-carbon hydrogen
  - FCC carbon capture
  - clean power
- **Grid carbon intensity.** A slider (default: the 2023 U.S. average) shows when electrifying furnaces cuts emissions and when it raises them.
- **Fuel gas.** Fuel gas is treated as an internal energy stream. Once furnaces go electric, you choose its outlet: burn it, reform it to hydrogen with CCS, or sell it.
- **Lifecycle CO₂e.** Upstream production, refinery and end use, per barrel.
- **Sources.** Numbered citations throughout, with a reference list at the bottom.

## Run it locally

Open `index.html` in any modern browser.

## Publish with GitHub Pages

1. Create a new repository on GitHub (for example `follow-the-barrel`).
2. Upload `index.html` and `README.md` to the repository root, or push them with git.
3. Go to **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, and save.
4. After a minute or two the site is live at `https://<your-username>.github.io/follow-the-barrel/`.

## About the numbers

This is an illustrative model, not a specific plant.

- **Crude cuts** are approximate public assays.
- **Unit yields** are typical textbook and licensor values.
- **TC2C** is calibrated to the Lummus/Aramco Arab Light case (about 75% high-value chemicals).
- **Flows** are % of crude volume. Chemicals and coke are shown as barrel-equivalents. Totals above 100% reflect volume gain and added hydrogen.
- **Gasoline** excludes the roughly 10% ethanol blended into U.S. gasoline at terminals.
- **On-site emissions** are set so the fuels refinery lands near the roughly 30 kg CO₂ per barrel typical of U.S. refineries.
- **Hydrogen** from steam methane reforming is taken at about 9 kg CO₂ per kg H₂.
- **Electric heat** assumes about 5 kWh replaces each kg of furnace CO₂, so break-even is about 0.2 kg CO₂/kWh.
- **Upstream crude** values are country averages from Masnadi et al. (2018). Renewable feedstock values are backed out of Argonne GREET results.
- **Downstream combustion** uses EPA fuel emission factors. Plastics and other chemicals count as zero until end of life, and renewable fuels' combustion CO₂ is biogenic and counted as zero.
- Full sources are listed at the bottom of the page.
- **Stream colors** in the cutaways and bottles are typical appearances. Real streams vary with crude and unit severity.

## Editing the model

All data sits in the `<script>` at the bottom of `index.html`:

| Object | What it holds |
|---|---|
| `CR` | Crude cut fractions (% of barrel) for each crude |
| `CF` | Refinery designs: how each cut is routed, and each unit's operating mode |
| `YL` | Unit yields (fraction of unit feed to each destination) |
| `INT`, `INTM` | Emission intensities (kg CO₂ per barrel of unit feed) and hydrogen use; `INTM` holds the renewable-mode overrides |
| `FD` | Renewable feedstocks and their upstream CO₂e |
| `E()` | The emissions engine: levers, grid intensity, fuel-gas outlet and lifecycle totals |
| `DS` | Downstream combustion factors by product |
| `INFO`, `INFOR` | Text for each unit card (crude and renewable modes) |
| `CATL` | Catalyst line for each unit |
| `SD`, `SMP` | Sample-bottle colors and descriptions, and which bottles each unit shows |
| `VZ` | The SVG cutaway drawing for each unit |
