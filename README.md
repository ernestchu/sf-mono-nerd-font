# SF Mono Nerd Font

Download [SFMonoNerdFont-Regular.otf](https://github.com/ernestchu/sf-mono-nerd-font/raw/refs/heads/main/sf-mono-nerd-font/SFMonoNerdFont-Regular.otf) directly.

Or patch it yourself if you need other font weights/styles

```sh
for file in sf-mono/*.otf; do
    fontforge -script ./FontPatcher/font-patcher -c $file -out sf-mono-nerd-font
done
```

