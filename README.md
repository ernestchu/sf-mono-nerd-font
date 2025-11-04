# SF Mono Nerd Font

Download [SFMonoNerdFont-Regular.otf] directly.

Or patch it yourself if you need other font weights/styles

```sh
for file in sf-mono/*.otf; do
    fontforge -script ./FontPatcher/font-patcher -c $file -out sf-mono-nerd-font
done
```

