# Tutorial

## Using dumpi-cortex

In the following tutorial, we will learn how to read 

### Reading a DUMPI file

```c
#include <cortex/cortex.h>
#include <cortex/post.h>
#include <string.h>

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

        cortex_dumpi_profile* profile = cortex_undumpi_open(filename);

        if(!profile) {
                fprintf(stderr,"Unable to open file %s\n",filename);
                exit(-1);
        }

        libundumpi_callbacks cbacks;
        memset(&cbacks,0,sizeof(cbacks));
        cbacks.on_init = handleDUMPIInit;

        cortex_dumpi_start_stream_read(profile);

        cortex_undumpi_read_stream(profile,&cbacks,NULL);

        cortex_undumpi_close(profile);

        return 0;
}
```

### Adding a translation function

TODO

### Posting MPI events

TODO