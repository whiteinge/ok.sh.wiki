```bash
ok.sh list_repos your-github-username _filter='.[] | select(.fork == false) | .clone_url'
```

This way you may backup all your repos that are not forks.
