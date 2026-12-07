👋 Hi, I'm Chandan!

I'm a developer who enjoys experimenting, building, and figuring things out one project at a time. My GitHub is basically a collection of things I've tried, things I'm learning, and things I'm slowly getting better at.

## 🚀 About Me

**🔭 What I'm working on:**
Full-stack web apps — most recently a multi-page library management system with a Flask + SQLite backend, complete with auth, an admin panel, and a notification system.

**🌱 Currently learning:**
Python (working through Harvard's CS50) alongside linear algebra, and picking up backend fundamentals — routing, sessions, database design — through Flask projects.

**💬 Things I like talking about:**
Web development, backend architecture, beginner-friendly machine learning concepts, or anything tech-related.

**🎯 Goals:**
Get comfortable with modern frameworks, build more polished full-stack projects, and eventually contribute to open-source.

**📫 Reach me:**
Email or Instagram — I'm always open to chatting or connecting.

## 🛠️ Tech Stack

<div align="center">

<img src="https://img.shields.io/badge/HTML-E34F26?logo=html5&logoColor=white&style=for-the-badge" />
<img src="https://img.shields.io/badge/CSS-1572B6?logo=css3&logoColor=white&style=for-the-badge" />
<img src="https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black&style=for-the-badge" />
<img src="https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white&style=for-the-badge" />
<img src="https://img.shields.io/badge/Flask-000000?logo=flask&logoColor=white&style=for-the-badge" />
<img src="https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white&style=for-the-badge" />
<img src="https://img.shields.io/badge/PHP-777BB4?logo=php&logoColor=white&style=for-the-badge" />
<img src="https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white&style=for-the-badge" />

</div>

## 📈 GitHub Stats

![Current Streak](https://streak-stats.demolab.com/?user=ALEX773-design&theme=dracula)

## 🔥 Projects

A few things I've built so far:

**[National Library](https://github.com/ALEX773-design/complete-library-sys.)**
A multi-page library web app — browse, search, and borrow books, track reading history and favorites, and manage your account. Flask + SQLite backend with a full admin panel: user management, book management, site-wide notifications, maintenance mode, and more.

**[Basic HTML Builder](https://alex773-design.github.io/Simple-website-builder/)**
A small tool that creates a basic HTML page and lets you save it.

**[School Website](https://github.com/ALEX773-design/sunshine)**
Simple HTML/CSS site — my first proper project.

More coming as I keep learning and experimenting.

## 🌐 Connect With Me

<p align="center">
<a href="https://www.linkedin.com/in/chandan-dasgupta-50b84a336?" target="_blank">
<img src="https://img.shields.io/badge/LinkedIn-0077B5?logo=linkedin&logoColor=white&style=for-the-badge" />
</a>
<a href="https://instagram.com/ca__13.46" target="_blank">
<img src="https://img.shields.io/badge/Instagram-E4405F?logo=instagram&logoColor=white&style=for-the-badge" />
</a>
<a href="mailto:chandandasgupta023@gmail.com">
<img src="https://img.shields.io/badge/Email-D14836?logo=gmail&logoColor=white&style=for-the-badge" />
</a>
</p>

## 💡 Highlights

- Always learning something new
- Enjoy building things end-to-end — frontend, backend, and the database underneath
- Trying to write cleaner, more production-minded code over time

```
#include <iostream>
using namespace std;

const int MAX = 20;

void display(int arr[], int n) {
    cout << "Array: ";
    for (int i = 0; i < n; i++)
        cout << arr[i] << " ";
    cout << endl;
}

int insertAt(int arr[], int n, int pos, int value) {
    if (n >= MAX || pos < 0 || pos > n)
        return n;
    for (int i = n; i > pos; i--)
        arr[i] = arr[i - 1];
    arr[pos] = value;
    return n + 1;
}

int deleteAt(int arr[], int n, int pos) {
    if (pos < 0 || pos >= n)
        return n;
    for (int i = pos; i < n - 1; i++)
        arr[i] = arr[i + 1];
    return n - 1;
}

int linearSearch(int arr[], int n, int key) {
    for (int i = 0; i < n; i++)
        if (arr[i] == key)
            return i;
    return -1;
}

int main() {
    int arr[MAX] = {10, 20, 30, 40, 50};
    int n = 5;
    display(arr, n);

    n = insertAt(arr, n, 2, 25);
    cout << "After inserting 25 at position 2" << endl;
    display(arr, n);

    n = deleteAt(arr, n, 4);
    cout << "After deleting the element at position 4" << endl;
    display(arr, n);

    int index = linearSearch(arr, n, 30);
    cout << "Element 30 found at index " << index << endl;

    arr[1] = 99;
    cout << "After updating index 1 to 99" << endl;
    display(arr, n);

    cout << "Time complexity: access O(1), search O(n), insert O(n), delete O(n)" << endl;
    cout << "Space complexity: O(n)" << endl;
    return 0;
}
```
```
#include <iostream>
using namespace std;

struct Node {
    int data;
    Node* next;
};

Node* insertBegin(Node* head, int value) {
    return new Node{value, head};
}

Node* insertEnd(Node* head, int value) {
    Node* node = new Node{value, nullptr};
    if (head == nullptr)
        return node;
    Node* temp = head;
    while (temp->next != nullptr)
        temp = temp->next;
    temp->next = node;
    return head;
}

Node* deleteValue(Node* head, int value) {
    if (head == nullptr)
        return head;
    if (head->data == value) {
        Node* temp = head;
        head = head->next;
        delete temp;
        return head;
    }
    Node* current = head;
    while (current->next != nullptr && current->next->data != value)
        current = current->next;
    if (current->next != nullptr) {
        Node* temp = current->next;
        current->next = temp->next;
        delete temp;
    }
    return head;
}

void traverse(Node* head) {
    while (head != nullptr) {
        cout << head->data << " -> ";
        head = head->next;
    }
    cout << "NULL" << endl;
}

int main() {
    Node* head = nullptr;
    head = insertEnd(head, 10);
    head = insertEnd(head, 20);
    head = insertEnd(head, 30);
    head = insertBegin(head, 5);
    cout << "After insertions: ";
    traverse(head);

    head = deleteValue(head, 20);
    cout << "After deleting 20: ";
    traverse(head);

    head = deleteValue(head, 5);
    cout << "After deleting 5: ";
    traverse(head);
    return 0;
}
```