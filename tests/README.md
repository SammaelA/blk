cmake -S tests -B tests/build && cmake --build tests/build && ctest --test-dir tests/build --output-on-failure

git switch main && git add blk.cpp && git commit -m "fixed adding empty block" && git switch tests && git rebase main

git push origin main && git push --force-with-lease origin tests
