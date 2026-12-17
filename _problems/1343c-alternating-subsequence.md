---
# generated: build_problems.py
pid: "1343C"
title: "1343C Alternating Subsequence"
---
{% raw %}
## Code

```cpp
#include <algorithm>
#include <iostream>
#include <vector>

using namespace std;

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int t {};
    cin >> t;

    for (int tc = 0; tc < t; tc++) {
        int n {};
        cin >> n;

        vector<long long> a(n);
        for (int i = 0; i < n; i++) {
            cin >> a[i];
        }

        long long ans = 0;

        for (int i = 0; i < n; ) {
            long long current_max = a[i];
            int j = i;

            for (; j < n && (a[i] > 0) == (a[j] > 0); j++) {
                current_max = max(current_max, a[j]);
            }

            ans += current_max;
            i = j;
        }

        cout << ans << '\n';
    }
}
```

{% endraw %}
