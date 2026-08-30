# AgentODRL

AgentODRL is a multi-agent system for translating natural-language data-rights policies into W3C ODRL. It uses an Orchestrator-Workers architecture to process policies with simple, parallel, and sequential-dependency structures.

This is the original repository cited in the paper. The latest maintained release of the code and dataset is available in the [research group repository](https://github.com/keman-ruc/wanle-Agentodrl). Please use that repository for the most up-to-date materials.

## Paper

**AgentODRL: A Large Language Model-based Multi-agent System for ODRL Generation**<br>
Wanle Zhong, Keman Huang, and Xiaoyong Du<br>
*Proceedings of the AAAI Conference on Artificial Intelligence (AAAI-26), 40(23), 19477–19485, 2026*

[[Paper](https://ojs.aaai.org/index.php/AAAI/article/view/39026)] [[DOI](https://doi.org/10.1609/aaai.v40i23.39026)]

## Code and Dataset

The maintained implementation and released research artifacts are hosted in the [research group repository](https://github.com/keman-ruc/wanle-Agentodrl):

- **Source code:** [`ODRL_V3/`](https://github.com/keman-ruc/wanle-Agentodrl/tree/main/ODRL_V3)
- **Full benchmark dataset:** [`merged_final_usecases.json`](https://github.com/keman-ruc/wanle-Agentodrl/blob/main/ODRL_V3/data_preparation/merged_final_usecases.json)
- **Experimental workflow outputs:** [`E3_usecases/`](https://github.com/keman-ruc/wanle-Agentodrl/tree/main/ODRL_V3/data_preparation/E3_usecases)
- **Result-calculation scripts:** [`result_calculation_scripts/`](https://github.com/keman-ruc/wanle-Agentodrl/tree/main/ODRL_V3/result_calculation_scripts)

The full benchmark contains 770 natural-language policy use cases:

- 440 simple use cases
- 220 parallel-relationship use cases
- 110 sequential-dependency use cases

The 70 seed cases used to construct the benchmark are also available:

- 40 simple cases: [`simple_usecases.json`](https://github.com/keman-ruc/wanle-Agentodrl/blob/main/ODRL_V3/data_preparation/simple_usecases.json)
- 20 parallel cases: [`complex_usecases_juxtaposition.json`](https://github.com/keman-ruc/wanle-Agentodrl/blob/main/ODRL_V3/data_preparation/complex_usecases_juxtaposition.json)
- 10 sequential-dependency cases: [`complex_usecases_progression.json`](https://github.com/keman-ruc/wanle-Agentodrl/blob/main/ODRL_V3/data_preparation/complex_usecases_progression.json)

## Citation

If you use AgentODRL or the released benchmark in your research, please cite:

```bibtex
@article{zhong2026agentodrl,
  title   = {AgentODRL: A Large Language Model-based Multi-agent System for ODRL Generation},
  author  = {Zhong, Wanle and Huang, Keman and Du, Xiaoyong},
  journal = {Proceedings of the AAAI Conference on Artificial Intelligence},
  volume  = {40},
  number  = {23},
  pages   = {19477--19485},
  year    = {2026},
  month   = mar,
  doi     = {10.1609/aaai.v40i23.39026},
  url     = {https://doi.org/10.1609/aaai.v40i23.39026}
}
```

## License

This repository is released under the [Apache License 2.0](LICENSE).
