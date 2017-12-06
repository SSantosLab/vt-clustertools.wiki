# Demo

Some example usage of how to run the modules of the pipeline. 

## Assigning members of a cluster  

To assign the members of a galaxy cluster we use the module `Memb-assign`. This module take as input a healpix ... and ... 

```bash
python -c \"import local_afterburner_4; local_afterburner_4.nike(cluster_pix=666)"
```

## Measuring the red-sequence properties

For a member catalog we can compute the red-sequence...

## Computing stellar masses

To compute the stellar mass for the members we ...

```bash
python -c "import nike; nike.parallel_compute_smass()"
```