Welcome to the TitaniumCloud wiki!

To count files in repo:

git ls-files | grep '[^(LICENSE)(gitignore)(jpg)(png)(md)(otf)]$' | xargs wc -l