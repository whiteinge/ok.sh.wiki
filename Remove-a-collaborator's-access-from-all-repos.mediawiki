```
#!/bin/bash
: ${OK:=ok.sh/ok.sh}
owner=${1:?Removes a user from all repos for which they are a collaborator. Usage: $0 <github owner> <github collaborator username> [ok.sh args...]}
user=${2:?Removes a user from all repos for which they are a collaborator. Usage: $0 <github owner> <github collaborator username> [ok.sh args...]}
shift 2
for repo in $($OK list_repos | cut -f 1); do
    $OK list_collaborators $owner/$repo | grep -q $user && echo $user is a collaborator to $repo && $OK $@ delete_collaborator $owner/$repo $user;
done
```