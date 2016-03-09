change text between two patterns in file:
### replace URL with new tag
```bash
sed -i 's/URL=.*\/">/URL='"$TAG"'\/">/g' doc-build/index.html
sed -i 's/URL=.*\/">/URL=latest\/">/g' doc-build/index.html
```