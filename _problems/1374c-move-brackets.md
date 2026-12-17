---
# generated: build_problems.py
pid: "1374C"
title: "1374C Move Brackets"
---
{% raw %}
## Code

```cpp
#include <iostream>
#include <string>
using namespace std;

int main() {
    int t;
    cin >> t;

    while (t--) {
        int n;
        string s;
        cin >> n >> s;

        int balance = 0;
        int moves = 0;

        for (char c : s) {
            if (c == '(')
                balance++;
            else
                balance--;

            if (balance < 0) {
                moves++;
                balance = 0;
            }
        }

        cout << moves << '\n';
    }

    return 0;
}
```

{% endraw %}
