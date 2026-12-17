---
# generated: build_problems.py
pid: "1520B"
title: "1520B Ordinary Numbers"
---
{% raw %}
## Code

```cpp
#include <iostream>

using namespace std;

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int t;
    cin >> t;
    while (t--) {
        long long n;
        cin >> n;
        int count = 0;
        for (int d = 1; d <= 9; ++d) {
            long long curr = d;
            while (curr <= n) {
                count++;
                curr = curr * 10 + d;
            }
        }
        cout << count << "\n";
    }
    return 0;
}
```

{% endraw %}
