# Tutorial

## Implementing new translations

This tutorial will be completed soon. If you want to see how translations are implemented, here are the basics:
* Sources for each algorithm implemented in MPICH are located in src/mpich
* The src/mpich-callbacks.c file contains the cortex_mpich_translation structure, which lists all the available translations. Algorithms that have not been implemented have a cortex_default_translate_* value. Algorithms that have been implemented have a cortex_mpich_translate_* value.
* Posting new MPI events from a translation function is done using the cortex_post_* functions.

## Providing an entire new set of translations

You can provide your own set of translations by providing a pointer to your own set of callbacks (same type as the normal callbacks) instead of CORTEX_MPICH_TRANSLATION when reading a dumpi file with the Cortex API.