Welcome to the TitaniumCloud wiki!

To count lines in repo:

git ls-files | grep '[^(LICENSE)(gitignore)(jpg)(png)(md)(otf)]$' | xargs wc -l