# DDMT

DDMT is a delta debugging approach driven by Metamorphic Testing. It integrates the ddmin algorithm with metamorphic testing, and it can be applied without using test oracles.

---

Here is the artifact for the paper “*Delta Debugging in the Absence of Test Oracles
Through Metamorphic Testing*”.

This artifact contains:

> Implementation of DDMT with five delta debugging variants
> > **ddmin-DDMT**
> > 
> > **Perses-DDMT**
> > 
> > **ProbDD-DDMT**
> > 
> > **WDD-DDMT**
> > 
> > **DDImage-DDMT**
> > 
> Experiment Replication Package.

> Experimental results.

---
# Replication Package details
```
DDMT/
├── Perses-DDMT              # implementation of the integration of Perse and MT
│   ├── ddmt/                # implementaion of MR_EMI
│   ├── readme                # Introduction for runing Perses-DDMT
├── ProbDD-DDMT              # implementation of the integration of ProbDD and MT
│   ├── readme                # Introduction for runing ProbDD-DDMT
├── WDD-DDMT              # implementation of the integration of WDD and MT
│   ├── readme                # Introduction for runing WDD-DDMT
├── ddmin-DDMT/             # implementation of the integration of ddmin and MT
│   ├── src/                # implementaion of auxiliary functions and MRs for subject programs
│   ├── printtokens/        # scripts for runing ddmin-DDMT
│   ├── replace/            # scripts for runing ddmin-DDMT
│   └── schedule/           # scripts for runing ddmin-DDMT
│   └── readme           # Introduction for runing ddmin-DDMT
├── DDImage-DDMT/             # implementation of the integration of DDImage and MT
│   ├── *.py                # implementaion of DDImage_DDMT and MRs for image classification
│   ├── readme                # steps for running DDImage_DDMT
├── benchmarks/             # Experimental results
│   ├── Compilers/          # results  on C compilers
│   ├── Siemens/            # summary of results on Siemens programs
│   ├── ImageClassifiers/            # Results on Image classifiers

```
---

---
# How to apply

> Readme file describes the details about each experiment:
> > **ddmin-DDMT**: [readme.md](./ddmin-DDMT/readme.md)
> > For example, run DDMT on subject replace,
> > ```bash
    /bin/sh replace/run.sh
> > **Perses-DDMT/ProbDD-DDMT/WDD-DDMT**: [readme.md](./Perses-DDMT/readme.md)
> > 
> > **DDImage-DDMT**: [readme.md](./DDImage-DDMT/readme.md)
> > 
---
