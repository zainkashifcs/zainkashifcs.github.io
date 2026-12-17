---
# generated: build_problems.py
pid: "1409B"
title: "1409B Minimum Product"
---
{% raw %}
## Code

```cpp
#include <iostream>
#include <algorithm>

using namespace std;

int main() {
    ios_base::sync_with_stdio(false);
    cin.tie(NULL);
    
    int t;
    cin >> t;
    
    for (int i = 0; i < t; i++) {
        long long a, b, x, y, n;
        cin >> a >> b >> x >> y >> n;
      
        long long da1 = min(n, a - x);
        long long db1 = min(n - da1, b - y);
        long long prod1 = (a - da1) * (b - db1);
        
        long long db2 = min(n, b - y);
        long long da2 = min(n - db2, a - x);
        long long prod2 = (a - da2) * (b - db2);
        
        cout << min(prod1, prod2) << "\n";
    }
    
    return 0;
}
```

{% endraw %}
