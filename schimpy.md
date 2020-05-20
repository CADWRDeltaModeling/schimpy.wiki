



Coding style:
Please use PEP 8 for style.
===== file do_something_real.py 

> """When a module has a single main functionality, common for standalone scripts, make the workhorse function name and file the same"""

> def do_something_real(varname):
>     """ This is the API function a client would call. Its arguments should be domain objects and real data structures
>            not "args" or (*args, **keywds) ... there may be exceptions if you are passing through very complex arguments
>            to another api like matplotlib or an optimization library. Please use numpydoc conventions"""

> create_arg_parser():
>    """ The create_arg_parser function can be automatically extracted using 
>        sphynx to create documentation for the standalone script. """

> main():
>     """ This will e the entry point for standalone scripting We use argparse there are many examples """
>     parser=create_arg_parser():
>     args = parser.parse_args
>     real_var0 = args.real_var0
>     do_something_real(real_var0)


> if __name__ == "__main__":
>     """ Please do not do more here """
>     main()
