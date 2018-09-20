# 1. Atom.

# 2. Clone the repo.

# 3. Symlink the repo from `~/.atom/dev/packages/`

```
cd /path/to/your/repo && \
ln -sf $PWD ~/.atom/dev/packages/minsky-link
```

# 4. Start Atom in development mode.

Start Atom in the project's own directory:
```
atom -d ./
```