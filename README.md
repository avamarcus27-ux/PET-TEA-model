# Simplified techno-economic model of enzymatic PET recycling: comparing process designs and evaluating how enzyme performance affects cost

A Python cost model that closely matches two published analyses of enzymatic PET recycling (2021 and 2025 designs), compares what made the newer design cheaper, and estimates how effective an enzyme must be for recycled PET to beat virgin PET on price.

The model's central output is the **minimum selling price (MSP)**: the lowest price at which a recycling plant covers all its costs, including a return on its investment. If recycled PET's MSP is below the market price of virgin PET, the process can compete.

![2021 vs 2025 cost comparison](images/Change_2021_2025.png)

## Key results

- **Validation (2021):** The model matches Singh et al. (2021) within 6% on MSP: \$1.82 vs \$1.93/kg TPA (2016\$). It matches their sensitivity rankings within ~2 percentage points per input.
- **2021 vs 2025:** The 2025 design is cheaper in every cost category. This model estimates \$1.36/kg rPET, within 10% of the paper's \$1.51 (2022\$).
- **Enzyme threshold:** An enzyme needs roughly 35–65% PET conversion in 24 hours for recycled PET to beat virgin PET (\$1.87/kg).

## Why it matters

PET (polyethylene terephthalate) is a widely used synthetic polymer, accounting for around 18% of global plastic production (Arnal et al. 2023). Most conventional plastics, including PET, do not break down naturally on a human timescale, making waste management crucial to limiting pollution in ecosystems.

Mechanical recycling works well for clean bottles, but much of the PET waste stream, such as colored bottles, thermoforms, and textiles, is unsuitable for it. Up to 70% of collected non-bottle rigid plastics in the U.S. end up in landfills (Murphy et al. 2025). Enzymatic recycling breaks PET back into its building blocks, terephthalic acid (TPA) and ethylene glycol (EG), at temperatures below 80 °C, so these harder waste streams can become new PET.

Whether that happens at scale depends largely on cost: a recycling plant only gets built if its product can compete with virgin PET made from petroleum.

## Method

The model was first validated against the 2021 design, including a sensitivity analysis using the input ranges from Singh et al. (2021), Table S21, and checked against the paper's supplementary tables. The 2021 and 2025 designs were then compared by cost category. Finally, published enzyme data were used to calculate the minimum enzyme conversion needed to beat virgin PET.

### Mass balance

Annual feed:

$$F = \dot{m} \cdot h$$

where $F$ = feed (kg/yr), $\dot{m}$ = feed rate (6,250 kg/h, i.e., 150 t/day), and $h$ = operating hours (7,884 h/yr, which is 90% uptime).

Clean PET = $F \cdot \phi$, where $\phi$ = PET fraction of the feed (0.95; the other 5% is contaminants). Each PET repeat unit (192.17 g/mol) plus 2 H₂O gives one TPA (166.13 g/mol) and one EG (62.07 g/mol), so the maximum is 0.864 kg TPA and 0.323 kg EG per kg PET.

2021 TPA output:

$$P_{TPA} = F \cdot \phi \cdot 0.864 \cdot Y_{TPA}$$

where $Y_{TPA}$ = 0.77 (0.95 pretreatment survival × 0.90 conversion × 0.90 recovery). Result: about 31.2M kg/yr, vs the paper's 31.1M.

The 2021 co-products were EG at 50% recovery and sodium sulfate at 76% recovery, both calculated from the clean PET ($F \cdot \phi$) and multiplied by the 0.90 conversion.

2025 rPET output: $P_{rPET} = F \cdot Y$, where $Y$ = 0.88 kg rPET per kg bale (back-calculated; see Limitations).

### Capital recovery factor

$$CRF = \frac{i(1+i)^n}{(1+i)^n - 1}$$

where $i$ = discount rate (10%) and $n$ = plant life (30 years). With these values, CRF ≈ 0.106, so each year the plant must earn about 10.6% of its capital cost to repay the investment with a 10% return. Annual capital charge = $CAPEX \cdot CRF$: \$124.1M × 0.106 ≈ \$13.2M/yr for 2021, and \$153M × 0.106 ≈ \$16.2M/yr for 2025.

### Minimum selling price

2021:

$$MSP = \frac{C_{feed} + C_{other} + CAPEX \cdot CRF - R_{EG} - R_{SS}}{P_{TPA}}$$

where $C_{feed}$ = feedstock cost (\$/yr), $C_{other}$ = all other operating costs (\$/yr), $R_{EG}$ and $R_{SS}$ = co-product revenue from EG and sodium sulfate (\$/yr), and $P_{TPA}$ = TPA produced (kg/yr).

2025:

$$MSP = \frac{C_{feed} + C_{other} + C_{enz} + CAPEX \cdot CRF}{P_{rPET}}$$

where $C_{enz}$ = enzyme cost (\$/yr) and $P_{rPET}$ = rPET produced (kg/yr). There is no co-product term, because EG is polymerized into the rPET.

Units: 2021 is \$/kg TPA in 2016\$; 2025 is \$/kg rPET in 2022\$.

### Enzyme analysis

Four engineered enzymes were evaluated using their 24-hour PET conversions from Arnal et al. (2023), measured at industrial-style conditions with an enzyme loading of 1 mg enzyme per g PET. Because the 2025 process reuses its reaction solution, unreacted PET gets extra passes, so yield responds less than proportionally to conversion. Yield was scaled as:

$$Y = Y_0\left[1 - k\left(1 - \frac{c}{0.90}\right)\right]$$

where $Y$ = rPET yield (kg/kg bale), $Y_0$ = base yield (0.88), $c$ = conversion in 24 h, 0.90 = the paper's base-case conversion, and $k$ = how strongly yield responds to conversion ($k = 1$ means fully proportional). $k = 0.5$ approximately reproduces the paper's sensitivity results (80% conversion → +6% MSP; 99% → −4%).

Enzyme cost per kg of rPET:

$$\frac{C_{enz}}{m_{rPET}} = \frac{m_{PET} \cdot L \cdot c_{enz}}{1000 \cdot m_{rPET}}$$

where $m_{rPET}$ = rPET produced (kg/yr), $m_{PET}$ = PET fed (kg/yr), $L$ = loading (mg enzyme per g PET; dividing by 1000 converts to kg per kg), and $c_{enz}$ = enzyme price (\$20/kg).

## 2021 vs 2025 design comparison

Every cost category fell between the two designs. The largest drop was feedstock (\$1.41 → \$0.45/kg), driven by cheaper PET bales (\$0.40 vs \$0.66/kg) and higher product yield. Other operating costs fell from \$0.91 to \$0.53/kg, mainly because ammonium hydroxide is recycled within the process, cutting acid and base use by more than 99%. Capital per kg also fell (\$0.57 → \$0.37/kg): total investment rose (\$124M → \$153M), but higher output more than offset it.

The 2025 design gives up the co-product credit (−\$0.44/kg in 2021): it produces no sodium sulfate, and EG is polymerized into rPET rather than sold. It is still cheaper overall.

![Sensitivity of the 2021 model](images/2021_Tornado_Plot.png)

## Enzyme comparison

Four engineered PET hydrolases (LCC-ICCG, PES-H1 L92F/Q94Y, HotPETase, FAST-PETase) were placed on the 2025 cost curve. LCC-ICCG and PES-H1 beat virgin PET; HotPETase and FAST-PETase do not. This holds for both $k = 0.5$ and $k = 1$.

PES-H1 sits about \$0.48/kg below virgin PET, so its enzyme loading could rise to roughly 20 mg/g (about 20× the tested loading, at \$20/kg enzyme) before it stops beating \$1.87. Its conclusion holds even if real-world loading is higher.

![Enzyme effectiveness](images/enzyme_effectiveness.png)

## Limitations

**Taxes and financing.** The model omits taxes and debt financing. For 2025, the 10% gap comes almost entirely from the capital charge (\$0.37 vs \$0.52/kg rPET); this is likely also the main cause of the 6% gap in 2021.

**Different products and dollar years.** The 2021 model prices TPA in 2016\$; the 2025 model prices finished rPET pellets in 2022\$. 2021 values were converted using the ratio implied by Murphy et al. (2025), who restate the 2021 base case (\$1.93/kg) as \$2.60/kg in 2022\$ (factor ≈ 1.35). The 2025 bar also includes polymerization costs that the 2021 bar does not, so the true improvement is larger than shown. The paper's own same-product comparison is \$2.27 → \$1.51/kg rPET (−34%).

**Assumed and back-calculated 2025 values.** The 2025 Supplementary Information was not available, so:
- Operating hours (7,884 h/yr), discount rate (10%), and plant life (30 yr) were assumed equal to Singh et al. (2021).
- rPET yield (0.88 kg per kg bale) was back-calculated from the paper's feedstock cost contribution (\$20M/yr ÷ \$0.46/kg ≈ 43.5M kg rPET/yr).
- Other operating costs were derived from the paper's total: \$43M − \$20M feedstock − \$2.8M enzyme.

Because yield was derived from the feedstock numbers, the feedstock row matching the paper (−1.2%) is not an independent check. The real tests are capital and total MSP.

**Conversion–yield calibration.** The paper only tested 80–99% conversion, and HotPETase (26%) and FAST-PETase (15%) sit far outside that range. The formula also breaks down at the extreme: at zero conversion it still predicts half the normal yield. The chart therefore shows both $k = 0.5$ and $k = 1$. Whether an enzyme beats virgin PET holds on both curves; exact dollar values below 80% conversion do not.

**Enzyme test conditions.** Arnal et al. (2023) tested the enzymes at 16.5% solids and at each enzyme's own optimal temperature (50–68 °C; pH 9.2 for HotPETase), while the 2025 design runs at 20% solids and 65 °C. The enzyme results are therefore approximate.

**Enzyme price.** Enzyme cost is \$20/kg for all four enzymes, the price Murphy et al. (2025) assume for LCC-ICCG at industrial scale. The other enzymes may cost more to produce.

## Sources

- Singh, A. et al. (2021). Techno-economic, life-cycle, and socioeconomic impact analysis of enzymatic recycling of poly(ethylene terephthalate). *Joule* 5, 2479–2503. https://doi.org/10.1016/j.joule.2021.06.015
- Murphy, N. P. et al. (2025). Process innovations to enable viable enzymatic poly(ethylene terephthalate) recycling. *Nature Chemical Engineering* 2, 309–320. https://doi.org/10.1038/s44286-025-00212-y
- Arnal, G. et al. (2023). Assessment of four engineered PET degrading enzymes considering large-scale industrial applications. *ACS Catalysis* 13, 13156–13166. https://doi.org/10.1021/acscatal.3c02922

## How to run it
https://colab.research.google.com/drive/1dKL87IbTkpqhbCePtS5zGrVrARbuX1kJ?usp=sharing

## About me

I'm Ava Marcus, a bioengineering student at Northeastern University 2029. I'm interested in biofuels and in the microbiology of plastic-degrading microorganisms, and I built this model to understand what it would take for enzymatic recycling to compete economically with virgin plastic. I'm currently seeking co-op opportunities in research or engineering, particularly in sustainability and biotechnology.

- Research website: https://my-research-website.vercel.app/
- LinkedIn / email: [TO ADD]
