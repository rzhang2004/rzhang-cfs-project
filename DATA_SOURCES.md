# Project data sources

- [Anthropic Economic Index](https://huggingface.co/datasets/Anthropic/EconomicIndex), Anthropic. The copies in `anthropic-economic-index/` are distributed under the source dataset's CC BY license. See [Labor market impacts of AI](https://www.anthropic.com/research/labor-market-impacts) for the exposure measure.
- [Occupational Employment and Wage Statistics](https://www.bls.gov/oes/tables.htm) and [Consumer Price Index](https://www.bls.gov/regions/northeast/data/consumerpriceindex_us_table.htm), U.S. Bureau of Labor Statistics. See the [SOC crosswalk](https://www.bls.gov/soc/2018/crosswalks.htm) and [OEWS classification guidance](https://www.bls.gov/oes/oes_ques.htm) for the historical occupation mappings.
- [American Trends Panel Wave 164](https://www.pewresearch.org/dataset/american-trends-panel-wave-164/), Pew Research Center. The notebook contains aggregate estimates. To rerun it, obtain Wave 164 from Pew and extract it so that `W164_Mar25/W164_Mar25/ATP W164.csv` is available locally.

To rerun the occupation wage notebooks, download the May 2025 **All data** archive from the BLS OEWS tables and extract it so the workbook is available at `oesm25all/oesm25all/all_data_M_2025.xlsx`.
