<html>
<body>
<!--StartFragment--><h1 id="Vim-Introduction" style="margin: 0px; padding: 0px; font-size: 24px; line-height: 1.25; letter-spacing: -0.01em; font-weight: normal; text-transform: none; color: rgb(23, 43, 77); border-bottom-color: rgb(255, 255, 255); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Oxygen, Ubuntu, &quot;Fira Sans&quot;, &quot;Droid Sans&quot;, &quot;Helvetica Neue&quot;, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; orphans: 2; text-align: start; text-indent: 0px; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Introduction<a href="https://confluence.nomura.com/ETCB/confluence/display/MOD/Vim#Vim-Introduction" class="anchorLink" title="Permalink to this definition" style="color: rgb(0, 82, 204); text-decoration: var(--aui-link-decoration); visibility: hidden; border-bottom-color: rgb(23, 43, 77);"><span class="aui-icon aui-icon-small aui-iconfont-link" style="--aui-icon-size:16px; --aui-icon-font:&quot;Adgs Icons&quot;; background-repeat: no-repeat; background-position: 0px 0px; border: none; display: inline-flex; font-size: 0px; height: var(--aui-icon-size); line-height: 0; margin: 0px; padding: 0px; position: relative; text-align: left; vertical-align: text-bottom; width: var(--aui-icon-size); --aui-ig:&quot;&quot;; text-decoration: none;"></span></a></h1><p style="margin: 10px 0px 0px; padding: 0px; color: rgb(23, 43, 77); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Oxygen, Ubuntu, &quot;Fira Sans&quot;, &quot;Droid Sans&quot;, &quot;Helvetica Neue&quot;, sans-serif; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">This page covers vim-specific steps for setting up your development environment to use clang tools and other linters/checkers.</p><h1 id="Vim-Vim" style="margin: 30px 0px 0px; padding: 0px; font-size: 24px; line-height: 1.25; letter-spacing: -0.01em; font-weight: normal; text-transform: none; color: rgb(23, 43, 77); border-bottom-color: rgb(255, 255, 255); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Oxygen, Ubuntu, &quot;Fira Sans&quot;, &quot;Droid Sans&quot;, &quot;Helvetica Neue&quot;, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; orphans: 2; text-align: start; text-indent: 0px; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Vim<a href="https://confluence.nomura.com/ETCB/confluence/display/MOD/Vim#Vim-Vim" class="anchorLink" title="Permalink to this definition" style="color: rgb(0, 82, 204); text-decoration: var(--aui-link-decoration); visibility: hidden; border-bottom-color: rgb(23, 43, 77);"><span class="aui-icon aui-icon-small aui-iconfont-link" style="--aui-icon-size:16px; --aui-icon-font:&quot;Adgs Icons&quot;; background-repeat: no-repeat; background-position: 0px 0px; border: none; display: inline-flex; font-size: 0px; height: var(--aui-icon-size); line-height: 0; margin: 0px; padding: 0px; position: relative; text-align: left; vertical-align: text-bottom; width: var(--aui-icon-size); --aui-ig:&quot;&quot;; text-decoration: none;"></span></a></h1><h2 id="Vim-Chooseaversion" style="margin: 10px 0px 0px; padding: 0px; font-weight: normal; text-transform: none; font-size: 20px; line-height: 1.5; letter-spacing: -0.008em; color: rgb(23, 43, 77); border-bottom-color: rgb(255, 255, 255); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Oxygen, Ubuntu, &quot;Fira Sans&quot;, &quot;Droid Sans&quot;, &quot;Helvetica Neue&quot;, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; orphans: 2; text-align: start; text-indent: 0px; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Choose a version<a href="https://confluence.nomura.com/ETCB/confluence/display/MOD/Vim#Vim-Chooseaversion" class="anchorLink" title="Permalink to this definition" style="color: rgb(0, 82, 204); text-decoration: var(--aui-link-decoration); visibility: hidden;"><span class="aui-icon aui-icon-small aui-iconfont-link" style="--aui-icon-size:16px; --aui-icon-font:&quot;Adgs Icons&quot;; background-repeat: no-repeat; background-position: 0px 0px; border: none; display: inline-flex; font-size: 0px; height: var(--aui-icon-size); line-height: 0; margin: 0px; padding: 0px; position: relative; text-align: left; vertical-align: text-bottom; width: var(--aui-icon-size); --aui-ig:&quot;&quot;; text-decoration: none;"></span></a></h2><div class="table-wrap" style="margin: 10px 0px 0px; padding: 0px; overflow-x: auto; color: rgb(23, 43, 77); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Oxygen, Ubuntu, &quot;Fira Sans&quot;, &quot;Droid Sans&quot;, &quot;Helvetica Neue&quot;, sans-serif; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">

Version | How to get | Pro | Con
-- | -- | -- | --
Default vim | (already installed) | No work required | No support for Language Server ProtocolCalls to clang-tidy etc. are not asynchronous which feels slower
gvim (vim-x11) | Ask desktop support to install vim-x11Use MobaXTerm for X11 server | GUI is more flexible and looks better than terminal version | No support for Language Server ProtocolCalls to clang-tidy etc. are not asynchronous which feels slower
vim 9.x | Build from source | Supports Language Server Protocol (clangd & code completion)Calls to clang-tidy etc. are asynchronous(you can use the editor checks are running in the background)Plugin manager is built in | No GUI support: Can't build with GUI support without X11 header files

</div></div></div></div><!--EndFragment-->
</body>
</html>Introduction
This page covers vim-specific steps for setting up your development environment to use clang tools and other linters/checkers.

Vim
Choose a version
Default vim	(already installed)	
No work required
No support for Language Server Protocol
Calls to clang-tidy etc. are not asynchronous which feels slower
gvim (vim-x11)	
Ask desktop support to install vim-x11
Use MobaXTerm for X11 server
GUI is more flexible and looks better than terminal version
No support for Language Server Protocol
Calls to clang-tidy etc. are not asynchronous which feels slower
vim 9.x	Build from source	
Supports Language Server Protocol (clangd & code completion)
Calls to clang-tidy etc. are asynchronous
(you can use the editor checks are running in the background)
Plugin manager is built in
No GUI support: Can't build with GUI support without X11 header files
Setup for Vim 9.x
FYI: Vim GitHub repository

If you want to use the latest version of Vim in the terminal, you will need to build it from source.

Please follow the steps below.

Replace {YOUR_ID} with the appropriate folder name

cd /local/1/appslog/{YOUR_ID}/
git clone https://github.com/vim/vim.git
./configure --prefix=/local/1/appslog/{YOUR_ID}/vim/
make
make install
Add to your PATH (in bash_profile or similar)

Replace {YOUR_ID} with the appropriate folder name

export PATH=/local/1/appslog/{YOUR_ID}/vim/bin:$PATH
Plugins
Overview
No matter which version of Vim you have chosen, adding features (such as clang-tidy integration) to Vim requires a few extra steps.

For most people, this is accomplished by installing 3rd-party plugins (which are written in vim script).

If you are using an older version of Vim, you will need to install a plugin manager (such as Vundle).

If you are using Vim 8.0 or newer, the plugin manager feature is built-in, so that step is not necessary.

Older Vim
Sam: I suggest gvim + syntastic for clang-tidy linting.



Syntastic will call linters like clang-tidy and cpplint and display the output (list of issues) in a location list.

FYI:

Calls to linters are not asynchronous, so your editor will be stuck / unusable while they are running. Clang Tidy can be slow!
If you have multiple linters configured, successive ones are only run if the previous linter returned no errors. That means if you have clang-tidy and cpplint configured, cpplint will only be run if clang-tidy returns no errors. You can adjust some of this behavior with your Syntastic configuration in your vimrc.
Configuration and plugin installation will be (partially) specific to the plugin manager you choose, so it has been omitted here.

Vim 8.0 and newer
Sam: I suggest vim 9.0 + ALE for clang-tidy linting and clangd code completion.



ALE will call linters like clang-tidy and cpplint asynchronously and display the output (list of issues) in a location list or quickfix window.

ALE also integrates with clangd to provide code completion suggestions.

ALE runs all linters asynchronously, and the output appears in the quickfix window once the linter has finished running. This means you can use your editor normally in the meantime without being blocked.

Create plugins folder
Your plugins should be located in: /home/{YOUR_ID}/.vim/pack/{NAME}/start 

Replace {YOUR_ID} with the appropriate folder name.

{NAME}  is completely arbitrary. Here, I have used vim-plugin .

Installing a plugin is at most a 2-step process:

Clone the plugin repo into the start  folder
If necessary, configure the plugin in your vimrc
These plugins will be loaded automatically when Vim starts.

Other Useful Plugins
Sam: Everyone has their own preferences about editor setup. These are some additional plugins I am using currently

https://github.com/vim-airline/vim-airline
Aesthetic only. Formats the status bar to look "nicer". Requires some configuration to get right, especially if you are using both gvim and terminal vim with the same .vimrc.
https://github.com/tpope/vim-fugitive
Git related features. Overlaps somewhat with gitgutter. I use this for :Git blame to show the last commit for each line.
https://github.com/tommcdo/vim-fugitive-blame-ext
Enhancement for vim-fugitive. Shows the last commit message for each line change (when running vim-fugitive :Git blame )
https://github.com/octol/vim-cpp-enhanced-highlight
Aesthetic only. "Better" syntax highlighting for C++.
https://github.com/airblade/vim-gitgutter
Git-related features. I use this to highlight lines that have been deleted or changes, stage individual lines for commit, and jumping between changes within a file.
https://ctrlpvim.github.io/ctrlp.vim/
Occasionally useful to search for / jump to files.
Example Vimrc Configuration
There is no drop-in configuration for Vim with several plugins. Your Vimrc configuration will depend on your person preference, plugin selection, and environment.

Below are excerpts from a sample Vimrc configuration.

Replace path/to/ with the appropriate folder name.

## General
syntax on
set nocompatible
set autochdir
set autoindent
set backspace=2
set cindent
set foldopen-=search
set hlsearch
set ignorecase
set iminsert=0
set imsearch=-1
set incsearch
set langmenu=en_US.UTF-8
set nocompatible
set nocursorline
set number
set ruler
set smartcase
set smartindent
 
" (Python)
autocmd Filetype python setlocal ts=2 sw=2 expandtab
autocmd Filetype python set autoindent
autocmd Filetype python set shiftwidth=4
autocmd Filetype python let python_highlight_all=1
 
" Encoding
set encoding=utf-8
 
" Vertical column
set colorcolumn=80
highlight ColorColumn ctermbg=darkgray
 
" Shortcuts
" (F4) Switch between .cpp and .h file
nmap <f4> :e %:p:s,.cpp$,.X123X,:s,.inl$,.X123X,:s,.h$,.cpp,:s,.X123X$,.h,<CR>
" (F9) Jump to your VIMRC
nmap <f9> :e $MYVIMRC<CR>
 
" Tabs
set shiftwidth=2
set tabstop=2 expandtab smarttab
set softtabstop=2
 
" Folding
set foldmethod=syntax
set foldlevelstart=99 " all folds open by default
set nofoldenable
For gvim + syntastic
You need to explicitly specify the linters you want to use.

See the Syntastic GitHub for other configuration options.

In this example, we are using Vundle for plugin management.

set guioptions-=m " remove dropdown menu bar
set guioptions-=T " remove shortcut (icons) menu bar
set ttimeoutlen=10
 
" Vundle Vim plugin manager
filetype off
set rtp+=~/.vim/bundle/Vundle.vim " NOTE: make sure this is correct!
   
" (plugins)
call vundle#begin()
Plugin '[Vundle](https://github.com/VundleVim/Vundle.vim)Vim/Vundle.vim'
Plugin 'vim-[syntastic](https://github.com/vim-syntastic/syntastic)/syntastic'
call vundle#end()
   
filetype plugin indent on
 
" (Syntastic)
let g:syntastic_python_checkers = ['pylint']
let g:syntastic_cpp_checkers = ['clang_tidy', 'cpplint']
let g:syntastic_cpp_auto_refresh_includes = 1
let g:syntastic_check_on_open = 1
let g:syntastic_check_on_wq = 0
let g:syntastic_auto_loc_list = 1
let g:syntastic_always_populate_loc_list = 1
let g:syntastic_aggregate_error = 1
let g:syntastic_clang_tidy_config_file = "path/to/.clang-tidy"
let g:syntastic_cpp_clang_tidy_args = "-p path/to/compile_commands.json"
For vim 9 + [ALE](https://github.com/dense-analysis/ale)
ALE finds your linters (clang-tidy, clang-check, cpplint, etc.) automatically.

See the ALE GitHub for other configuration options.

let g:ale_c_build_dir = 'path/to/ModelEx/build'
let g:ale_cpp_parse_compile_commands = 1
let g:ale_open_list = 1
let g:ale_set_quickfix = 1
let g:ale_completion_enabled = 1