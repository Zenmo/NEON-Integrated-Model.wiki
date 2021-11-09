The model has an agent-based structure. This means that all energy demand and supply are calculated within agents. The agent-based structure maintains flexibility for dynamic energy transition models. Many agents are either supplying or consuming energy, however, this does not have to be the case. They could also supply at some times and consume at others, or only decide upon transition dynamics. Therefor the traditional categorization of agents is let down in this model. Instead the documentation follows an alphabetical list of agents. However, to give the reader some structure an list of all agents and their roles is supplied below.

***

| **Agent type** | **Agent population**  | **Agent classification**   | **Agent role**  | **Agent description** |
|---|---|---|---|---|
| [Main](https://github.com/ZEnMo/NEON-Integrated-Model/wiki/Agents/_edit#main) | - | environment | - | main environment other agents live in |
| [PowerPlant](https://github.com/ZEnMo/NEON-Integrated-Model/wiki/Agents#powerplant) | - | - | - | general power plant others inherit from |
| GasPowerPlant | gasPowerPlants | technological object | electricity and supply  | gas power plant generating electricity and heat |
| CoalPowerPlant | coalPowerPlants | technological object | electricity and heat supply  | coal power plant generating electricity and heat |
| NuclearPowerPlant | nuclearPowerPlants | technological object | electricity supply  | nuclear power plant generating electricity and heat |
| PVSystem | pVSystems| technological object | electricity supply  | PV system generating electricity |
| WindFarm | windFarms| technological object | electricity supply  | wind farm generating electricity |
| HydroPowerPlant | hydroPowerPlants | technological object | electricity supply  | hydro power plant generating electricity |
| WasteIncinerationPlant| wasteIncinerationPlants | technological object | electricity and heat supply  | waste incineration combined heat and power plant |
| BiomassCHP | biomassCHPs | technological object | electricity and heat supply  | Biomass combined heat and power plant |
| BiomassDigestionPlant | biomassDigestionPlants | technological object | electricity, heat and biogas supply  | Biomass digestion plant |
| BiomassGasificationPlant | biomassGasificationPlants | technological object | electricity, heat and biogas supply  | Biomass gasification plant |
| Province | provinces | placeholder | electricity demand | geograhpic area with heat, fuel and electricity demand |

***

## Main
The main agent is a computational agent in AnyLogic which can be seen as the environment in which other agents live. Therefor it also contains most code. Connections between agents, aggregates of agent populations and agent representations on maps are calculated in the main. 

***

## PowerPlant
Power plants are the '_parent_' (see [this page on agent inheritance](https://anylogic.help/anylogic/agentbased/inheritance.html)) agent type defining similar characteristics for all power plants. Note this is just a type, the actual populations are defined on a specific type of power plants to enable more detailed energy system modelling. The parent agent type is a way to model general aspects of all types which inherit from the general parent type.

The following parameters are defined forall power plants, originating from the excel [Power plants NL.xlsx](https://github.com/ZEnMo/NEON-Integrated-Model/blob/main/Data/Power%20plants%20NL.xlsx). The data was obtained from combining databases by the grid operetor [TenneT](https://www.tennet.org/bedrijfsvoering/ExporteerData.aspx), [WRI's Global Power Plant Database](https://datasets.wri.org/dataset/globalpowerplantdatabase), and a review of Dutch power plant operators. See the source in the excle or the data tab in the Wiki for a further description.


| **Parameter name** | **Description** |
|---|---|
| producer | power plant owner |
| powerPlant | power plant name |
| name | unit name |
| city | city |
| capacityMWel | rated nominal electric power |
| capacityMWth | rated nominal thermal power |
| technology | specific technology |
| chpBoolean | boolean if the power plant is a combined heat and power plant |
| typeInMo | type in merit order, can be _Must-run_, _Dispatchable_ or _Volatile_ |
| latitude | power plant latitude |
| longtitude | power plant longtitude |
| province | province power plant is located in to connect to province agents |
| weatherLocation | closest weather station to connect to weather database, is usually at province level except for offshore wind |
| startOperatingYear | start operating year of power plant |
| status | status of power plant, can be _Operational_, _Decommissioned_, _Maintenance_, _Mothballed_, _Dismantled_, _Installed Capacity_, _Scheduled_, or _Potential_. See capacity expansion for futher detail. |
| primaryFuel | primary fuel used |
| secondaryFuel | secondary fuel used |
| secondaryFuelPercentage | percentage of secondary fuel used |
| tertiaryFuel | tertiary fuel used |
| tertiaryFuelPecentage | percentage of tertiary fuel used |

All agents inheriting from the PowerPlant type are structured underneath.

***

### GasPowerPlants
Gas power plants include all current gas power plants in the Netherlands.
In general these power plants hold to the parameters in the [PowerPlant](https://github.com/ZEnMo/NEON-Integrated-Model/wiki/Agents#powerplant) agent. Specific options are described here.
Technology options within gas power plants are:

| **Technology options** | **Fuel** | **Description** |
|---|---|---|
| Conventional | Natural gas | Conventional gas turbine |
| OCGT | Natural gas | Open cycle gas turbine, or ordinary gas turbine. Less efficient but cheaper to use, start up and operate than CCGT. Can be used as gas peaker |
|CCGT | Natural gas | Closed cycle gas turbine. More efficient but also more expensive to build and less flexible in operation |

Other important parameters for Gas turbines are:
* Fuel, as gas turbines could be used for green gas combustion, or be retrofitted for hydrogen combustion.
* CHP, gas power plants can be connected to district heating, making them a CHP and giving them a 'Must-run' status in the Merit-order if heat is required


***

### NuclearPowerPlants
Nuclear power plants include the single nuclear power plant currently operating in the Netherlands, and 9GW of expansion as described in Dutch [policy studies](https://www.rijksoverheid.nl/documenten/rapporten/2020/03/09/systeemeffecten-van-nucleaire-centrales-in-klimaatneutrale-energiescenarios-2050).
In general these power plants hold to the parameters in the [PowerPlant](https://github.com/ZEnMo/NEON-Integrated-Model/wiki/Agents#powerplant) agent. Specific options are described here.
Technology options within gas power plants are:

| **Technology options** | **Fuel** | **Description** |
|---|---|---|
| Conventional | Natural gas | Conventional gas turbine |
| OCGT | Natural gas | Open cycle gas turbine, or ordinary gas turbine. Less efficient but cheaper to use, start up and operate than CCGT. Can be used as gas peaker |
|CCGT | Natural gas | Closed cycle gas turbine. More efficient but also more expensive to build and less flexible in operation |

Other important parameters for Gas turbines are:
* Fuel, as gas turbines could be used for green gas combustion, or be retrofitted for hydrogen combustion.
* CHP, gas power plants can be connected to district heating, making them a CHP and giving them a 'Must-run' status in the Merit-order if heat is required


***
