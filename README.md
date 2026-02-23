# RiskMeasures

This repository contains **input data only** for a portfolio optimization model focused on **Sustainable Aviation Fuel (SAF) production in Brazil**.  
There is no optimization code in this repository; the files here are intended to be consumed by a separate modeling workflow (for example in Python, Julia, GAMS, or similar tools).

## Overview

The dataset combines:
- historical commodity price series for uncertain market conditions,
- process conversion and generation coefficients,
- production capacity limits, and
- operating expenditure assumptions.

Together, these inputs support scenario-based and risk-aware portfolio optimization studies for Brazilian biofuel/biorefinery systems relevant to SAF value chains.

## File descriptions

- `historicalprices.csv`  
  Time-indexed historical prices (`q`) for key products/commodities (`fre`, `sug`, `eth`) used to represent price uncertainty across scenarios or periods.

- `conversions.csv`  
  Resource-to-process conversion matrix. Each row represents a `(resource, process)` pair, and columns hold conversion coefficients for model resources/products.

- `generation.csv`  
  Process-level generation/yield coefficients for selected outputs by process.

- `Capacity.csv`  
  Installed or assumed process capacities (with units), used as upper bounds in process throughput constraints.

- `OPEX.csv`  
  Operating expenditure assumptions by saleable product, including cost values and units.

## Notes

- File names and column labels are kept as provided by the source dataset.
- Values are raw model inputs and should be versioned/validated before use in production studies.
