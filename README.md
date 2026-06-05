# modern-cpp-notes

## Repo 定位

這個 repository 用來整理 Modern C++ 對 Firmware Engineer 真正有用的理解框架。
目標不是收集語法大全，而是把記憶體、安全性、效能、物件生命週期與面試高頻題目整理成可以長期回看的骨架。

## 為什麼現代 Firmware Engineer 需要 Modern C++

- 韌體程式不只追求能動，還要兼顧資源限制、可維護性、可測試性與安全性。
- 現代 C++ 提供 RAII、smart pointer、move semantics、template abstraction 等能力，可以降低資源管理錯誤。
- 很多韌體團隊雖然不是寫到最新標準，但面試與實務都會期待你理解現代 C++ 的設計思維。

## 面試高頻主題

- 記憶體模型、pointer、reference 與物件生命週期
- virtual function、vtable 與多型成本
- RAII、smart pointer 與 ownership
- move semantics、copy semantics 與效能取捨
- template、STL container、concurrency 與 error handling

## 學習順序

1. 先理解記憶體模型與基本語意，避免只記語法不懂行為。
2. 再補上 OOP、virtual dispatch、RAII 與 ownership model。
3. 之後理解 move semantics、template 與 STL，建立可維護程式設計觀念。
4. 最後整理 concurrency、error handling 與面試輸出。

## 建議閱讀順序

1. [C++ 記憶體模型](docs/01-cpp-memory-model.md)
2. [Pointer 與 Reference](docs/02-pointers-and-references.md)
3. [物件導向程式設計](docs/03-object-oriented-programming.md)
4. [Virtual Function 與 VTable](docs/04-virtual-functions-and-vtable.md)
5. [RAII](docs/05-raii.md)
6. [Smart Pointer](docs/06-smart-pointers.md)
7. [Move Semantics](docs/07-move-semantics.md)
8. [Template](docs/08-templates.md)
9. [STL Container](docs/09-stl-containers.md)
10. [C++ Concurrency](docs/10-cpp-concurrency.md)
11. [Error Handling](docs/11-error-handling.md)
12. [面試題整理](docs/12-interview-questions.md)

## 文件結構

- `docs/`：各章節骨架
- `templates/`：章節模板與面試題模板
- `progress/`：進度追蹤與複盤 checklist

## 進度追蹤

完整版本請看 [progress/learning-checklist.md](progress/learning-checklist.md)。

- [ ] C++ 記憶體模型
- [ ] Pointer 與 Reference
- [ ] 物件導向程式設計
- [ ] Virtual Function 與 VTable
- [ ] RAII
- [ ] Smart Pointer
- [ ] Move Semantics
- [ ] Template
- [ ] STL Container
- [ ] C++ Concurrency
- [ ] Error Handling
- [ ] 面試題整理
- [ ] 完成第一輪閱讀
- [ ] 每章補上 1 個 ownership 或 lifetime 例子
- [ ] 每章整理至少 3 題面試題
- [ ] 能用自己的話說明常見 C++ 語意陷阱
- [ ] 完成一次整體複盤
