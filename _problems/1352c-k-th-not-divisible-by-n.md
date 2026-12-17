---
# generated: build_problems.py
pid: "1352C"
title: "1352C K-th Not Divisible by n"
---
{% raw %}
## Code

```cpp
#include <iostream>

using namespace std;

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int t {};
    cin >> t;

    for (int tc = 0; tc < t; tc++) {
        long long n {};
        long long k {};
        cin >> n >> k;

        long long lo = 1;
        long long hi = 2 * k;

        while (lo < hi) {
            long long mid = lo + (hi - lo) / 2;
            if (mid - mid / n >= k) {
                hi = mid;
            }
            else {
                lo = mid + 1;
            }
        }

        cout << lo << '\n';
    }

    return 0;
}
```

{% endraw %}
