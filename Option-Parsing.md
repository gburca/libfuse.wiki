### Introduction

FUSE provides some ways to simplify option handling. You may parse the arguments and manually tell FUSE about them or you may ask FUSE to parse the command line for you. 

No matter if you choose one of these methods or both, you have to initialize the structure fuse_args to store the arguments: 

parameter
in/out
Description 

int argc
input
Argument count 

char **argv
input
An array of '\0' ended strings with the arguments 

Initialization examples: 
    
    // Initialize an empty argument list
    struct fuse_args args = FUSE_ARGS_INIT(0, NULL);
    
    
    // Initialize an argument list with the values of
    

// the command line as received by 
    
    main
    
    struct fuse_args args = FUSE_ARGS_INIT(argc, argv);
    

  


## fuse_opt_add_arg

This function lets you to manually add arguments to the struct fuse_args list. 

parameter
in/out
Description 

fuse_args *args
output
The fuse_args list where the new argument will be stored 

char *argv
input
The argument to be added to the fuse_args list 

In the example below, we assume a command line syntax where the second argument is specific to some filesystem implementation. All other arguments are FUSE native arguments. 

  

    
    
     int main(int argc, char *argv[])
     {
          struct fuse_args args = FUSE_ARGS_INIT(0, NULL);
          int i;
          
          for(i = 0; i 

## fuse_opt_parse

This function parses the options (optionally with your help). 

Parameter
in/out
Description 

struct fuse_args *args
input
The given fuse_args list where argc and argv can be found. 

void *private_data
output
Private data where I can store my FS-specific information parsed from the options. 

struct fuse_opt *myfs_opts
input
The list of options acceptable by my filesystem 

int (*myfs_opt_proc)(void *private_data, const char *arg, int key,struct fuse_args *outargs)
input
The pointer to a function callback that will be called to handle each argument found in the command line by fuse_opt_parse 

In the example below, we assume a command line syntax where the arguments specific to some filesystem implementation are mixed with the FUSE native arguments. 

Examples: 
    
    static int myfs_opt_proc(void *data, const char *arg, int key, struct fuse_args *outargs)
    {
         if (key == FUSE_OPT_KEY_NONOPT && myparameter == NULL) {
                 myparameter = strdup(arg);
                 return 0;
         }
         return 1;
    }
    
    int main(int argc, char *argv[])
    {
         struct fuse_args args = FUSE_ARGS_INIT(argc, argv);
    
         fuse_opt_parse(&args, NULL, NULL, myfs_opt_proc);
    
         return fuse_main(args.argc, args.argv, &my_operations, NULL);
    }
    

  

    
    //This one adds a new argument before calling fuse_main():
    int main(int argc, char *argv[])
    {
         struct fuse_args args = FUSE_ARGS_INIT(argc, argv);
    
         fuse_opt_parse(&args, NULL, NULL, NULL);
         fuse_opt_add_arg(&args, "-omodules=subdir,subdir=/foo");
    
         return fuse_main(args.argc, args.argv, &my_operations, NULL);
    }
    
    
    //And a more complex example:
    struct myfs_config {
         int mynum;
         char *mystring;
         int mybool;
    };
    
    enum {
         KEY_HELP,
         KEY_VERSION,
    };
    
    #define MYFS_OPT(t, p, v) { t, offsetof(struct myfs_config, p), v }
    
    static struct fuse_opt myfs_opts[] = {
         MYFS_OPT("mynum=%i",          mynum, 0),
         MYFS_OPT("-n %i",             mynum, 0),
         MYFS_OPT("mystring=%s",       mystring, 0),
         MYFS_OPT("mybool",            mybool, 1),
         MYFS_OPT("nomybool",          mybool, 0),
         MYFS_OPT("--mybool=true",     mybool, 1),
         MYFS_OPT("--mybool=false",    mybool, 0),
    
         FUSE_OPT_KEY("-V",             KEY_VERSION),
         FUSE_OPT_KEY("--version",      KEY_VERSION),
         FUSE_OPT_KEY("-h",             KEY_HELP),
         FUSE_OPT_KEY("--help",         KEY_HELP),
         FUSE_OPT_END
    };
    
    static int myfs_opt_proc(void *data, const char *arg, int key, struct fuse_args *outargs)
    {
         switch (key) {
         case KEY_HELP:
                 fprintf(stderr,
                         "usage: %s mountpoint [options]\n"
                         "\n"
                         "general options:\n"
                         "    -o opt,[opt...]  mount options\n"
                         "    -h   --help      print help\n"
                         "    -V   --version   print version\n"
                         "\n"
                         "Myfs options:\n"
                         "    -o mynum=NUM\n"
                         "    -o mystring=STRING\n"
                         "    -o mybool\n"
                         "    -o nomybool\n"
                         "    -n NUM           same as '-omynum=NUM'\n"
                         "    --mybool=BOOL    same as 'mybool' or 'nomybool'\n"
                         , outargs-&gt;argv[0]);
                 fuse_opt_add_arg(outargs, "-ho");
                 fuse_main(outargs-&gt;argc, outargs-&gt;argv, &my_operations, NULL);
                 exit(1);
    
         case KEY_VERSION:
                 fprintf(stderr, "Myfs version %s\n", PACKAGE_VERSION);
                 fuse_opt_add_arg(outargs, "--version");
                 fuse_main(outargs-&gt;argc, outargs-&gt;argv, &my_operations, NULL);
                 exit(0);
         }
         return 1;
    }
    
    int main(int argc, char *argv[])
    {
         struct fuse_args args = FUSE_ARGS_INIT(argc, argv);
         struct myfs_config conf;
    
         memset(&conf, 0, sizeof(conf));
    
         fuse_opt_parse(&args, &conf, myfs_opts, myfs_opt_proc);
    
         return fuse_main(args.argc, args.argv, &my_operations, NULL);
    }
    
