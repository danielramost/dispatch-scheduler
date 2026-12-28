# Python-Based Power Plant Dispatch Planning Tool for a German Supply Area

Project description and requirements taken from the original document created by Prof. Freiburg for the course Sustainable Energy Systems, Master Automation & IT, TH Köln, Faculty 10, Campus Gummersbach.

## 1\. Objective

The objective of this Master project is to develop a Python-based scheduling tool for the time-resolved dispatch of electricity generation in a realistic German supply area. The tool shall represent current dispatch practice in Germany as far as relevant for demand coverage, generation scheduling, market timeframes, balancing energy, economic dispatch, technical availability, and the legal framework, particularly the German Energy Industry Act (Energiewirtschaftsgesetz, EnWG). Detailed grid topology and power flow calculations are explicitly excluded; the project focuses on time-resolved demand and supply balancing.

## 2\. Goal and Scope

The students shall first define a realistic German supply area, such as a large city, region, or municipal supply area. The selected area shall have an annual electricity consumption of at least approximately 5000 GWh. The definition must be based on original and reliable sources, preferably reports or data from network operators, municipal utilities, energy suppliers, official statistics, or regulatory authorities. All data sources and assumptions must be referenced clearly.

Based on the selected area, the annual electricity consumption shall be decomposed into a time-resolved load profile. The model shall represent realistic demand characteristics over one year, including seasonal, weekly, and daily variations. The resulting demand profile shall be suitable for dispatch planning and scenario analysis.

The tool shall model the overall scheduling process (including the economical component and respective trading / market activities) and include scenarios for available electricity generation sources relevant to the selected area, including residential photovoltaic generation, solar parks, windparks, and conventional as well as renewable thermal power plants. Generation models shall consider technical availability and, where applicable, weather dependency, especially for renewable generation. The dispatch shall follow the merit order principle, using appropriate technical and economic assumptions. The merit order and the resulting dispatch shall be implemented and visualized.

The project shall distinguish between different scheduling and market-related timeframes: long-term contracts, day-ahead scheduling, intraday adjustments, spot market concepts, balancing power/control energy, and bilateral or peer-to-peer contractual supply concepts. These concepts shall be linked to the dispatch logic in a technically correct and understandable way. The tool shall include the "make or buy" process of plant operators based on the day-ahead market and the long term contracts already fixed. The tool shall contain an overview about the economy for included power plants in the scope of one year.

Control energy shall be considered as part of the scheduling tool. The model shall show when balancing energy would be required, for example in the case of forecast deviations, unplanned demand peaks, or reduced renewable generation. The difference between planned dispatch and activated balancing energy shall be clearly explained.

The legal and regulatory framework shall be considered with focus on the EnWG and its relevance for secure electricity supply, market roles, balancing responsibility, and system operation. The legal framework shall be reflected in the assumptions and discussion, but a detailed legal analysis is not required.

## 3\. Scenarios

The tool shall be applied to several scenarios, including at least:

- Normal operation over one representative year.
- Planned or unplanned demand peaks.
- Weather-related generation deviations, e.g. low photovoltaic generation during a summer day.
- At least one future scenario, such as electric vehicle integration, battery integration, or a system with a very high share of renewable energy.
