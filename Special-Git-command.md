This will delete everything in the history of that file. The problem is that the file is present in the history.

git filter-branch --index-filter 'git rm -r --cached --ignore-unmatch filename' HEAD

git filter-branch --index-filter 'git rm -r --cached --ignore-unmatch node_modules/spdx-exceptions/test.log' HEAD

git filter-branch --index-filter 'git rm -r --cached --ignore-unmatch npm-test.log' HEAD

From <https://stackoverflow.com/questions/19573031/cant-push-to-github-because-of-large-file-which-i-already-deleted> 


git filter-branch --index-filter 'git rm -r --cached --ignore-unmatch libs/trv-auth-2.0.0.tgz libs/trv-auth-local-proxy-1.3.0.tgz' HEAD