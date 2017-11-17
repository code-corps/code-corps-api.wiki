# Introduction

While building the Code Corps API on my local machine, a Mac Book Pro running OSX Sierra I ran across a series of issues during the build/setup process.  While these issues may be unique to my particular machine and configuration, the process of researching them uncovered enough information to suggest that they may be not entirely uncommon.  This page was created in the hopes of assisting others who may encounter these setup issues.  

All of these issues take place during after dependencies have been acquired, that is, after the mix deps.get command has been run.  They issues manifest during the next step in the installation process the mix ecto.create command.

# Issue 1: rebar3 will not build idna
If you see an error similar to this:
    > Updating package registry...
>     ===> Uncaught error in rebar_core. Run with DEBUG=1 to see stacktrace or consult rebar3.crashdump
>     ===> When submitting a bug report, please include the output of `rebar3 report "your command"
>     ** (Mix) Could not compile dependency :idna,

This may be the result of a flawed erlang installation.  If you built your erlang from source, you may wish to rebuild with all options enabled or, and this was what finally solved the issue for me, use a pre-packaged build such as the ESL Erlang installer found here: https://www.erlang-solutions.com/resources/download.html

# Issue 2: comeonin module build process cannot find make or gcc even if they are installed
If you see an error similar to this:
> Makefile: No such file or directory make: No rule to make target Makefile. Stop.  (Mix) Could not compile with      make (exit status: 2). Depending on your OS, make sure to follow these instructions:

>Mac OS X: You need to have gcc and make installed. Try running the commands "gcc --version" and / or "make --version". If these programs are not installed, you will be prompted to install them.

>Linux: You need to have gcc and make installed. If you are using Ubuntu or any other Debian-based system, install the packages "build-essential". Also install "erlang-dev" package if not included in your Erlang/OTP version. If you're on Fedora, run "dnf group install 'Development Tools'".

First, follow the instructions here: https://github.com/riverrun/comeonin/wiki/Requirements BUT change this line:
  sudo ln -s /usr/bin/gcc /usr/bin/gcc-4.2 
to: 
  sudo ln -s /usr/bin/gcc /usr/local/bin/gcc-4.2

Then you will need to blank out your .profile (or .bash_profile, etc) file if you are using any shell other than /bin/sh — apparently the Makefile tries to use /bin/sh and gets confused by other shells, especially if they have aliases or complicated environment setups as anyone who has used a shell for more than a couple months is likely to.

# Issue 3: Comeonin.Bycrypt module is not found
If you see an error similar to this:
>     ** (CompileError) lib/code_corps_web/controllers/token_controller.ex:4: module Comeonin.Bcrypt is not loaded and could not be found
>         (stdlib) erl_eval.erl:670: :erl_eval.do_apply/6
>         (elixir) lib/kernel/parallel_compiler.ex:121: anonymous fn/4 in Kernel.ParallelCompiler.spawn_compilers/1

Do all of the steps for issue  2.  Then add the bcrypt_elixir dependency to the main mix.exs file. (you may need to do mix deps.get at this point ot fetch the dependency) Finally change the Makefile for the bcrypt build itself (this will be under deps/bcrypt_elixir) itself: hardcode the path to erlang instead of relying on the eval the Makefile uses. Apparently that eval can get log file paths mixed into with the erlang executable path