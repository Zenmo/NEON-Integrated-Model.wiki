This page describes the energy balancing algorithms. Energy is balanced across energy carriers and on multiple time scales (hourly, daily and annually).

# Energy demand
Energy demand calcuations are performed in the following order: 
1. Heat demand
2. Mobility demand
3. Electricity demand

This is done because when using **sector coupling** heat and mobility demand are required before one can calculate the demand of electric heating and mobility solutions. Demand supply management options are only possible for electricity demand, which can be the electricity demand of mobility options as cars or heating (within boundaries to maintain comfortable temperatures at all times).

## Heat demand

## Mobility demand

## Electricity demand
Electricity demand is calculated on a **quarterly** basis. The quarterly demnad profiles originate from [NEDU consumption profiles](https://www.nedu.nl/documenten/verbruiksprofielen/), which state the fraction of the total electricity demand consumed for each quarter of the year. Multiplying this fraction with the total electricity demand per sector per [province](https://github.com/ZEnMo/NEON-Integrated-Model/wiki/Agents#province).


# Energy supply

# Energy balancing
Energy balancing, demand supply maanamgement and storage is performed before grid calculations.

# Grid calculations

## Heating grids

## Gas grids

## Electricity grids