Welcome to the CommunityKit Wiki!

How to count lines of code: git ls-files | grep -v "Tests" | grep -v "Support" | grep ".cs" | xargs wc -l