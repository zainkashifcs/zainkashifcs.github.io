---
# generated: build_problems.py
pid: "2188B"
title: "2188B Seats"
---
{% raw %}
## Code

```cpp
#include <algorithm>
#include <cstdio>
#include <iostream>

int main() {
    std::ios::sync_with_stdio(false);
    std::cin.tie(nullptr);

    std::freopen("pails.in", "r", stdin);
    std::freopen("pails.out", "w", stdout);

    int x {}, y {}, m {};
    std::cin >> x >> y >> m;

    int ans = 0;

    for (int i = 0; i * x <= m; i++) {
        for (int j = 0; i * x + j * y <= m; j++) {
            ans = std::max(ans, i * x + j * y);
        }
    }

    std::cout << ans << '\n';
}
```

{% endraw %}
