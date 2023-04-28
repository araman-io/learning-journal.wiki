## Vim Plugins
```
ctrlp.vim
nerdtree
vim-sensible
vimwiki
vim-fugitive
```

## vimrc
```
set guifont=Lucida_Console:h11
set nowritebackup
set nobackup
set nocompatible
set noundofile
set hlsearch

filetype plugin on
syntax on
colorscheme desert

" Vim Wiki
let g:vimwiki_list = [{'path': '~/work/vimwiki/', 'syntax': 'markdown'}]

" CtrlP
let g:ctrlp_map = '<c-p>'
let g:ctrlp_cmd = 'CtrlP'

"nerdtree
map ,e :NERDTree<ENTER>
map ,cd :cd %:p:h<ENTER>
```

### Installing plugins on windows using vim package manager
The second step is important and the names `pack` and `start` are important. `pack` indicates that it is a vim packae and `start` indicates that all plugins here should be autoloaded
```
cd ~/vimfiles
mkdir -p pack/myplugins/start 
cd pack/myplugins/start
git clone https://github.com/preservim/nerdtree.git
...
...
...
```
