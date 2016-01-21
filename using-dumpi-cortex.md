# Tutorial

## Using dumpi-cortex

In the following tutorial, we will learn how to read 

### Reading a DUMPI file

dumpi-cortex's API is very similar to that of libundumpi (the reader part of DUMPI). It exposes the same set of functions, but prefixed by `cortex_`. The following code sample illustrates how to read a DUMPI file with the dumpi-cortex API and install a callback so that a message is printed on `stdout` when MPI_Init is encountered.

```c
#include <cortex/cortex.h>
#include <cortex/post.h>
#include <string.h>

/**
 * This function with be called whenever MPI_Init is encountered when
 * reading the DUMPI file.
 */
static int handleDUMPIInit(const dumpi_init *prm, uint16_t thread,
                        const dumpi_time *cpu, const dumpi_time *wall,
                        const dumpi_perfinfo *perf, void *uarg) {
        printf("MPI_Init called\n");
        return 0;
}

int main(int argc, char** argv) {

        if(argc != 2) {
                printf("Usage: %s dumpifile.bin\n", argv[0]);
                exit(-1);
        }

        const char* filename = argv[1];

        /* Open a DUMPI file and get a cortex_dumpi_profile pointer */
        cortex_dumpi_profile* profile = cortex_undumpi_open(filename);

        if(!profile) {
                fprintf(stderr,"Unable to open file %s\n",filename);
                exit(-1);
        }

        /* Create a set of callbacks to associate with MPI calls */
        libundumpi_callbacks cbacks;
        memset(&cbacks,0,sizeof(cbacks));
        cbacks.on_init = handleDUMPIInit;

        /* Start reading the file */
        cortex_dumpi_start_stream_read(profile);

        /* Read the stream of function calls from the file */
        cortex_undumpi_read_stream(profile,&cbacks,NULL);

        /* Close the file */
        cortex_undumpi_close(profile);

        return 0;
}
```
Note that contrary to DUMPI's API, you don't need to define all the callbacks when creating your libundumpi_callbacks structure; default callbacks are provided that simply do nothing of their corresponding MPI call.

### Adding a translation function

The point of dumpi-cortex is to be able to translate an MPI call into a set of other MPI calls. To do so, dumpi-cortex provides a set of functions of the following form:
```c
int cortex_translate_MPI_Fun(const dumpi_fun *prm, uint16_t thread, const dumpi_time *cpu, const dumpi_time *wall, const dumpi_perfinfo *perf, void *uarg)
```
Where `fun` should be replaced with a particular MPI function. For example for `MPI_Send`, the translation function is:
```c
int cortex_translate_MPI_Send(const dumpi_send *prm, uint16_t thread, const dumpi_time *cpu, const dumpi_time *wall, const dumpi_perfinfo *perf, void *uarg);
```
These functions are weak symbols in the *libcortex* library; their default behavior is to translate the MPI event into itself (no change). These functions can be overwritten to define more complex translation.

In the following code, we not only read the file, but also print a message on `stdout` whenever libcortex tries to translate `MPI_Init`, and then post the same event.

```c
#include <cortex/cortex.h>
#include <cortex/post.h>
#include <string.h>

/**
 * This function with be called whenever MPI_Init is encountered when
 * reading the DUMPI file.
 */
static int handleDUMPIInit(const dumpi_init *prm, uint16_t thread,
                        const dumpi_time *cpu, const dumpi_time *wall,
                        const dumpi_perfinfo *perf, void *uarg) {
        printf("MPI_Init called\n");
        return 0;
}

int main(int argc, char** argv) {

        if(argc != 2) {
                printf("Usage: %s dumpifile.bin\n", argv[0]);
                exit(-1);
        }

        const char* filename = argv[1];

        /* Open a DUMPI file and get a cortex_dumpi_profile pointer */
        cortex_dumpi_profile* profile = cortex_undumpi_open(filename);

        if(!profile) {
                fprintf(stderr,"Unable to open file %s\n",filename);
                exit(-1);
        }

        /* Create a set of callbacks to associate with MPI calls */
        libundumpi_callbacks cbacks;
        memset(&cbacks,0,sizeof(cbacks));
        cbacks.on_init = handleDUMPIInit;

        /* Start reading the file */
        cortex_dumpi_start_stream_read(profile);

        /* Read the stream of function calls from the file */
        cortex_undumpi_read_stream(profile,&cbacks,NULL);

        /* Close the file */
        cortex_undumpi_close(profile);

        return 0;
}

int cortex_translate_MPI_Init(const dumpi_init *prm, 
                              uint16_t thread, 
                              const dumpi_time *cpu,
                              const dumpi_time *wall,
                              const dumpi_perfinfo *perf,
                              void *uarg) {
        printf("overloaded cortex_translate_MPI_Init called\n");
        cortex_post_MPI_Init(prm,thread,cpu,wall,perf,uarg);
        return 0;
}
```

### Posting MPI events

As you can guess from the previous section, posting MPI events within a translation function is done using functions of the form
```c
int cortex_post_MPI_Fun(const dumpi_fun *prm, uint16_t thread, const dumpi_time *cpu, const dumpi_time *wall, const dumpi_perfinfo *perf, void *uarg);
```
For example:
```c
int cortex_post_MPI_Send(const dumpi_send *prm, uint16_t thread, const dumpi_time *cpu, const dumpi_time *wall, const dumpi_perfinfo *perf, void *uarg);
```
Note: `uarg` should always be the `uarg` parameter passed as last argument of the cortex_translate_ function we are in. DO NOT PASS ANYTHING ELSE.

### Calling translations within translations

The `cortex_post_` functions will post an MPI event that will then be read by the appropriate user-provided callback. If, for example, you have provided a translation function for `MPI_Send` and a translation function for `MPI_Bcast`, and the later uses `MPI_Send` internally, using `cortex_post_MPI_Send` inside `cortex_translate_MPI_Bcast` will post an `MPI_Send` event (the callback associated with `MPI_Send` will be called). If your intention is to use the translated version of `MPI_Send` inside `MPI_Bcast`, replace the call to `cortex_post_MPI_Send` by a call to `cortex_translate_MPI_Send`.

If you need to be sure to always use the translations functions, then you can always use the `cortex_translate_` functions in place of the `cortex_post_` functions. The former's default behavior is to call the corresponding `cortex_post_` function.