# Less is More: Tuning Configurable Systems with Imperfect Fidelity

>Configuration tuning is essential for optimizing the performance of highly configurable systems, e.g., throughput or runtime, under a given environment. Yet, this is a challenging process as there can be many options to tune, and configuration measurement is often highly expensive. In this paper, we demonstrate the phenomenon of ``less can be more'': system configuration tuning can be greatly improved with much superior budget utilization by partially tuning under the imperfect-fidelity---an environment that is similar, but cheaper to measure, compared with the concerned perfect-fidelity of environment under which the system should be tuned. We codify a conceptual framework of fidelity for configurable systems, drawing on which allows us to propose MFTune, a tuner that proactively explores in the space of $>10^4$ possible imperfect-fidelity settings to approximate a useful one, which strikes for the wideness of tuning. This creates high-quality seeds for the perfect-fidelity, which in turn ensures the tuning depth. Experiment results against $10$ state-of-the-art tuners, obtained from running diverse real-world systems for $19$ months $24 \times 7$, show that MFTune performs considerably better on $83.33$\% cases with up to $19.34\%$  improvement while achieving hours of budget saving in general. 


## Subject Systems

| System        | Domain     | Performance        | 
|---------------|------------|--------------------|
| MySQL         | Database   | Throughput (tps)   | 
| PostgreSQL    | Database   | Throughput (tps)   | 
| Tomcat        | Web server | Throughput (rps)   |
| HTTPD         | Web server | Throughput (rps)   | 
| GCC           | Compiler   | Runtime (ms)        | 
| Clang         | Compiler   | Runtime (ms)        | 

## Compared Tuning Algorithms

| Tuner        | Fidelity        | Strategy      | Domain        | Year |
|--------------|-----------------|---------------|---------------|------|
| PromiseTune  | Single-fidelity | Model-based   | Configuration | 2026 |
| HEBO         | Single-fidelity | Model-based   | General       | 2022 |
| GA           | Single-fidelity | Model-free    | General       | 2020 |
| FLASH        | Single-fidelity | Model-based   | Configuration | 2018 |
| BestConfig   | Single-fidelity | Model-free    | Configuration | 2017 |
| SMAC         | Single-fidelity | Model-free    | General       | 2011 |
| PriorBand    | Multi-fidelity  | Model-free    | General       | 2023 |
| DEHB         | Multi-fidelity  | Model-free    | General       | 2021 |
| BOHB         | Multi-fidelity  | Model-based   | General       | 2018 |
| Hyperband    | Multi-fidelity  | Model-free    | General       | 2018 |

## Repository Structure

- DataEval/: raw data and analysis scripts  
- MFTune-compiler/: GCC/Clang tuning  
- MFTune-db/: MySQL/PostgreSQL tuning  
- MFTune-web/: Tomcat/HTTPD tuning  

## Module Documentation

Each module provides detailed setup and usage instructions:

- MFTune-db/[README.md](https://github.com/Anonymous-MFTune/MFTune/tree/main/MFTune-db)  
- MFTune-web/[README.md](https://github.com/Anonymous-MFTune/MFTune/tree/main/MFTune-web)  
- MFTune-compiler/[README.md](https://github.com/Anonymous-MFTune/MFTune/tree/main/MFTune-compiler)  
- DataEval/[README.md](https://github.com/Anonymous-MFTune/MFTune/tree/main/DataEval)  

## Citation
```text
@misc{ye2026moretuningconfigurablesystems,
      title={Less Is More: Tuning Configurable Systems with Imperfect Fidelity}, 
      author={Yulong Ye and Miqing Li and Tao Chen},
      year={2026},
      eprint={2608.00759},
      archivePrefix={arXiv},
      primaryClass={cs.SE},
      url={https://arxiv.org/abs/2608.00759}, 
}
```

## License

