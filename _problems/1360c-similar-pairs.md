---
# generated: build_problems.py
pid: "1360C"
title: "1360C Similar Pairs"
---
{% raw %}
## Code

```cpp
#include <iostream>
#include <vector>
#include <algorithm>

using namespace std;

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int t;
    cin >> t;
    for (int tc = 0; tc < t; ++tc) {
        int n;
        cin >> n;
        vector<int> a(n);
        int even = 0, odd = 0;

        for (int i = 0; i < n; ++i) {
            cin >> a[i];
            if (a[i] % 2 == 0) {
                even++;
            } else {
                odd++;
            }
        }

        if (even % 2 == 0 && odd % 2 == 0) {
            cout << "YES\n";
        } else {
            sort(a.begin(), a.end());
            int i;
            for (i = 0; i + 1 < n; ++i) {
                if (a[i + 1] - a[i] == 1) {
                    cout << "YES\n";
                    break;
                }
            }
            if (i == n - 1) {
                cout << "NO\n";
            }
        }
    }
    return 0;
}
```

{% endraw %}
