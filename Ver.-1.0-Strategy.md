- **What is it**: Defining what work items need to happen for v1.0. From here we can determine our work back schedule.
- **Authors**: Yuta Yamamoto
- **Spec Status**: Draft

# 1. Overview

## 1.1. Narrative

## 1.2. What is shipping in v1
- richcat: _rich_ `cat` command.

# 2. Timeline for v1.0
- **0.0**
  - [x] Standard output

- **0.1** - Make release
  - [x] Support pager (#20)

- **0.2** - Improve usability
  - [x] Command acceleration (#31, #35)
  - [x] Refactoring (#32)
  - [x] Update README (#37)

- **0.3** - Make stable base features <-[NOW]
  - [x] Support csv columns (#18)
  - [x] Handle error input (#39, #51, #52)

- **0.4** - Update main process
  - 0.4.0 - Main update
    - [x] Refactoring (#48)
    - [x] Auto adjust width (#42)
    - [x] Surround markdown preview by Panel (#53)
  - 0.4.1 - Support wildcard input
    - [ ] Support wildcard input (#40, #49)
  - 0.4.2 - Small update and fix
    - [ ] Fix broken pipe (#55)
    - [ ] Decolate help (#62)
  - 0.4.3 - Update CSV usability
    - [ ] Add option for decide how many columns do you preview in CSV (#58)
    - [ ] Add index option in CSV (#59)

- **0.5** - Improve support filetypes
  - 0.5.0 - Support Jupyter Notebook files
    - [ ] Support `.ipynb` files (#5)
  - 0.5.1 - Support JSON files
    - [ ] Support `.json` files (#6)