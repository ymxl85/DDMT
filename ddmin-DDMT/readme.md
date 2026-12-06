## The integration of ddmin and metamorphic testing

The core ddmin algorithm is implemented by [DD.py](./src/DD.py).

For ddmin-DDMT:
-
> the integration of the mrtest with DD.py is via [DDMT.py](./src.DD.py)
> 
> scripts for implementing MRs of different subject programs can be found under [MR](./src/MR)

## How to Apply

Run the corresponding script directly for each subject:

```bash
/bin/sh printtokens/run-mr1.sh
/bin/sh replace/run.sh
/bin/sh schedule/run.sh

