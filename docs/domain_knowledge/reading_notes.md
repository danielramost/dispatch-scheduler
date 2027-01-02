# Research tasks 

- [x] Understand TSO responsibilities and legal obligations
- [x] Understand electricity market participants and their interactions
- [x] Understand balancing groups and scheduling responsibilities
- [X] Understand long-term, day-ahead and intraday scheduling
- [X] Understand balancing energy and reserve markets
- [ ] Select a realistic German supply area
- [ ] Establish system boundaries, inputs and outputs
- [ ] Define and decompose functional requirements
- [ ] Establish acceptance criteria and approve architecture

### Basic terms (participants of the market and the electric system)

- **Transmission System Operator (TSO)**: Operates the extra-high-voltage grid (220/380 kV). There are four in Germany. Large conventional power plants and large renewable energy plants are connected to this grid. Large batteries can be too.
- **Distribution System Operator (DSO)**: Operates the medium-voltage grid (< 220 kV>). Connect households, businesses, and most **decentralized smaller renewables** (rooftop PV, small wind).
- **Generator / Plant Operator**: Operates power plants (conventional or renewable), **decides when to produce** based on costs and market prices, and **submits binding 15-minute generation schedules** (Fahrpläne) to the TSO.
- **Trader**: Buys and sells bulk electricity on wholesale exchanges (like EEX or EPEX SPOT) or via bilateral contracts with producers and wholesalers.
- **Supplier**: Procures electricity (via own plants or wholesale trading) and sells it to end customers (households, industry), **handling metering**, contracting, and billing.
- **Balancing Responsible Party (BRP) / Bilanzkreisverantwortlicher (BKV)**: Manages a **Balancing Group** (Bilanzkreis), which can be understood as a virtual energy account. Every single feed-in point and consumption meter in Germany must belong to a Bilanzkreis. The BKV is legally and financially responsible for ensuring that **total feed-ins equal total withdrawals** in their group for **every 15-minute interval**.
- **Regulator:** Government authority overseeing everything.

The most important thing to keep in mind is that the participants operate in different timeframes. Generators, suppliers, and balancing groups operate in discrete 15-minute blocks. In contrast, TSOs and DSOs operate continuously in real time. The first group tries to balance the group on paper, but in the end, it's the TSO who has to balance the grid and activates balancing energy from balancing responsible parties.

## TSO responsibilies and obligations

According to the law (Energiewirtschaftsgesetz), the TSO operates the high-voltage grid, making it available for plant operators and suppliers. They also have to guarantee grid stability and power delivery even when the generators or consumers don't act as planned.

The actions a TSO implements when the frequency fluctuates is better described in the following section. For now, the summary according to the EnWG is:

- Section 13a compensation and adjustments whenever redispatch is required. The TSO might need a plant to increase or decrease the active power injected to the grid, which can be expensive for the plant operator or cheaper (if it has to slow down and saves fuel).
- Section 13b refers to prevent power plants scheduled for decommissioning to do so. If the plant is important to keep as reserve, the TSO might ask the operator to remain like that and compensate them for the costs of remaining operating.
- Section 13d describes the "Grid Reserve". This is related to section 13b and are the plants used to solve congestion. These plants are slow, so they can't be used for primary control.
- Section 13e defines "Capacity Reserve", which is the real reserve for emergencies and does not participate in the electricity market. They should provide 2 GW of total capacity across Germany and be ready to kick in when required. They are paid a fee for being available and have contracts directly with TSOs.
- Section 13k mentions "use instead of curtailment". It describes "controllable loads", which can be estimated and scheduled to reduce active power generation. If says it's related to electricity-related bottlenecks. This is out of the scope of the project.
- Section 13l should not enter the project. It mentions inertia control and short-circuit power, which is grid-related and hence, out of scope. Also, it's about real time control, not scheduling.

### Energy balancing

A distinction is made between the terms balancing services, balancing capacity, and balancing energy. Balancing services is the general term for balancing capacity and balancing energy. Balancing capacity describes the availability of capacity for system stabilization, and balancing energy is the actual amount of energy activated and utilized in the event of frequency deviations.

There are three types of balancing services in Germany:

- **FCR (frequency containment reserve)**: It's the fastest, within 30 seconds. It's temporary. There is a market for this service, called the **capacity market**. This is the primary reserve.
- **aFRR (automatic frequency restoration reserve)**: It has to be deployed within a maximum of 5 minutes. The FCR helps to estimate the deficit or surplus and the corresponding mFRR (positive or negative) activates. These providers operate in the aFRR energy market. This is the secondary reserve.
- **mFRR (manual frequency restoration reserve)**: It has to be fully delivered in 12.5 minutes. Also distinguishes between positive and negative correction actiones. These providers operate in the mFRR energy market. This is the tertiary reserve.

An example of activation of balancing energy could be the following one:

Köln is under the control of TSO Amprion. An example balancing group manager is RheinEnergie. So, RheinEnergie should plan a day ahead how to cover the expected demand of its users. They plan in 15-minute windows, deciding where to buy or sell the amount of energy they expect to need or produce. In case they want to buy, they could either contact a producer directly or trade on the day ahead market. This plan is sent to the TSO.

The next day, the forecasts might deviate from the plan, so RheinEnergie can sell or buy additional energy in the intraday market. If the difference between planned and actual consumption is still not balanced, the TSO activates balancing energy.

Depending on the deviation, different types of balancing energy activates, but in the end, if they are not enough, there is another layer called the "Capacity Reserve", which are standby power plants kept aside specifically for emergencies.

The final stage is load shedding.

The project lives in the first two stages: market and balancing energy. Both day ahead and intraday can be simulated, and balancing energy can be modelled simply as a block energy purchase at a premium price. No need to also model the reserve market.

In case of a **surplus** instead of deficit, the BKV tries to sell the excess energy in the markets. In case there are no buyers, they can also pay a "cost of disposal" to get rid of the energy. This can be done with battery operators, pumped-hydro plants, or even another generator willing to shut down temporarily.

In case the group balancing manager can't get rid of the surplus energy, the TSO also activates control energy but to throttle down first level plants or activate storage or flexible loads (the same ones the manager can try to sell the excess to). Then, the last resort is generation shedding.

## Electricity market

Spot means immediate trade or acquisition of energy. It doesn't mean short-term. However, for the energy market, it means trading energy that will be consumed in the next day or even in the next minute.

Key components:

- buyer
- seller
- order
- order book
- reference price (market clearing price - MCP)
- delivery period
- supply curve
- demand curve

The buyers and sellers send orders, that are quantities of energy they want to buy or sell, at a specific price. The order book is a list of all orders, and for the day ahead market, it's open until 12:00pm CET of the day before the delivery day. At that time, the MCP is calculated by crossing the demand and supply curves.

This calculation is done in blocks of 15 minutes. Before October 2025, it was done in blocks of one hour. This is a change that came from the EU regulation to align the day ahead and intraday markets. Before that date, generators had to fix their generation after the day-ahead market closed it in the intraday market. Now, both markets operate in the same timeframe.

One important detail is that the MCP is limited to a range between the highest sale price and the lowest purchase price. Clearing houses impose minimum order values for prices and quantities (0.1 MW and 0.1 €/MWh). In case of extreme deficit of generation, there is a second auction with modified top prices to try to cover the needs of the market. In case this doesn't work, there would not be MCP and everybody has to purchase energy directly in the intraday market, or rely on the TSO reserve capacity to cover the needs. 

In the day ahead market, orders are not matched one to one. The clearing house simply matches volumes, which come from the orders.

The intraday market also allows auction, but it works mostly with continuous trading orders. In this market, orders can be matched one to one, and they are usually binding in periods of 15 minutes, 30 minutes or 1 hour. Another important detail is energy can be traded even in the minute previous to delivery.

Once the day ahead auction closes, the reference price rules only the traded volume. After this, the intraday market opens, and the prices start varying again. There might be intraday auctions to set a reference price for a part of the day or the entire day, but that only applies to negotiations for delivery within the day excluding what was traded in the day ahead auction.

As the prices vary per availability of renewables or a dispatchable plant anticipating a problem, we need a randomizer to simulate the price fluctuations according to the conditions we decide to model.

### Merit order and marginal cost

The producers interested in selling energy in the market are sorted from the cheapest to more expensive. Each producer should calculate their marginal cost, which indicates how much it costs a producer to generate one additional MWh of electricity.

Depending on the demand curve, not all of the producers will have to step in and generate energy. This is what makes it possible to have varying prices across the day, and allows the cheapest producers to be more profitable. In theory, this also incentivizes the producer to reduce their marginal cost to remain competitive.

### Long-term contracts

In order to secure power availability, power plant operators and traders sign contracts with suppliers. That way they have secured revenue, and the supplier has secured energy supply.

The price in these contracts can come from Exchange Futures (e.g., EEX) or Bilateral / OTC Contracts & PPAs (Power Purchase Agreements).

This is where the "buy or make" decision comes in. A plant operator that knows what they have to deliver can decide to keep their plants off whenever the market offers better prices, for example PV in Summer.

For the purpose of scheduling, a long-term contract is simply a known quantity of energy that has to be delivered at a certain price. It should not be negotiated in the market from the BKV point of view. They count on the agreed power delivery, however it could be modelled from the point of view of the plant operator as a negotiation with the market.

### Fahrplan

Once the day-ahead prices have been defined and the generators know their commitments, each balancing group submits a schedule (Fahrplan in German) to the TSO. This schedule indicates how much energy is expected to be generated, sold, purchased, and consumed in each **15-minute interval** of the next day.

One important detail to keep in mind is that a balancing group manager acts as a producer, consumer, or trader in the energy markets, but as BKV manager for the TSO. A plant generator, energy supplier, or trader can be balancing groups themselves, and try to secure contracts to cover their estimated demand and sell any remaining energy.

It's also possible that smaller players group below a single BKV which trades the combined needs and available energy from its members in the market and report to the TSO, but each member will be either a producer or consumer and might have or not supply contracts with low-level customers.

## Demand and generation characteristics

An annual supply area demand of 5,000 GWh/year equals ~416.7 GWh/month and an average continuous power of ~571 MW (5,000,000 MWh / 8,760 h). This is roughly the scale of a large German city.

These average values are not enough for the simulator because demand fluctuates across the day, the week, and each season. This means that power must balance instantaneously in every 15-minute interval, and that's where the time-resolved shape (MW peaks and valleys) enter.

The Load Duration Curve covered in class is a way to represent this fluctuation. It is a curve that shows the cumulative demand of a supply area over a period of time. All 8,760 hourly (or 35,040 quarter-hourly) loads sorted from highest to lowest. Left edge = peak load (P_max); right edge = minimum baseload; area under the curve = total annual energy (W_el,a).

### Generation modelling

Distinguishes non-dispatchable renewables, such as PV and wind, and dispatchable thermal plants, such as conventional gas/coal and renewable biomass.

The slides mention some key metrics to take into consideration for the model:

- Full-Load Hours (T_a): W_el,a / P_r (equivalent hours at 100% rated power to produce annual energy).
- Level of Utilization / Capacity Factor (m): P' / P_r = T_a / 8,760 h.
- Guaranteed Power (gesicherte Leistung): Reliable capacity during worst-case peak demand.

Nuclear, coal, and gas have high levels of utilization, and hence, high percentages of guaranteed power. Renewables on the other hand have very low levels of utilization, and hence, very low percentages of guaranteed power. A special case of renewable are biomass plants, which sit in the middle between the two.

The residual load is what remains after subtracting the renewable generation from the total demand. It can be written as: 

Residual Load(t) = Total Demand(t) − PV(t) − Wind(t)

A positive residual load must be covered by dispatchable power plants, storage, or by importing. A negative residual load must be covered by exporting or storage.

### Marginal cost calculation

We can apply the following formula to calculate the short-run marginal cost (SRMC) for a power plant: 

$$
SRMC = \frac{P_{fuel}}{\eta_{el}} + \frac{P_{CO2} \cdot EF_{fuel}}{\eta_{el}} + C_{VOM}
$$

- $P_{fuel}$ is the fuel price in €/MWh.
- $\eta_{el}$ is the net electrical efficiency (MWh_el / MWh_fuel), which varies per plant type.
- $P_{CO2}$ is the CO2 emission cost in €/tCO2
- $EF_{fuel}$ is the fuel-dependent CO2 emission factor (tCO2/MWh_fuel)
- $C_{VOM}$ is the variable operating and maintenance costs in €/MWh

The same formula applies for renewables, but PV and wind are free of CO2 emission costs and fuel costs. Additionally, their variable operating and maintenance costs are close to zero, so producing energy with them is practically free.

In general, this is the order from cheaper to more expensive accordint to the SRMC, which has units of €/MWh:

1. PV / wind
2. Biomass
3. Lignite
4. Coal
5. Gas
6. Gas turbine

Gas turbines are considerably more expensive than gas plants, and their efficiency is usually lower, close to biomass and lignite. However, they are the fastest to activate and deactivate, making them ideal for covering short-term imbalances. 

Gas and coal are sensitive to prices of fuel, with coal being cheaper in general, but it's not a rule. Coal generates more CO2 emissions than gas, so it is more affected by CO2 prices.

Once the marginal cost is calculated per plant, the market settles the prices for all of the plants by organizing them from cheapest to most expensive and matching them against the demand curve. The curve resulting from ordering plants this way is known as the **merit order curve**. 

### Economic landscape over a year

To calculate how much each plant operator makes in a year, the MCP over that year determines the revenue in €/MWh, while the amount of energy they produce determines how much they make in total. Remember that the market and merit order determine if a plant sells energy or not.

As the variable costs represent the cost of producing 1 MWh and varies per plant type, the total variable costs during the year can be calculated as the sum of the variable costs for each MWh produced.

Additionally, the fixed costs and initial investment costs also contribute to the yearly profit. Of course, the investment costs are prorated over the lifespan of the plant.

# TODO

- [ ] Update functional requirements specifying we are a TSO. The scheduling tool could help them simulate when balancing energy might be required, though the simulator could also come in handy for balancing group managers. Anyway, the professor said it should be a TSO. Keep the requirements grounded to the following one, no matter who the user is: **a simulator of dispatch scheduling**.

# References

Course slides
https://www.epexspot.com/en/basicspowermarket
https://www.regelleistung.net/en-us/Basics-of-balancing-services/What-are-balancing-services
