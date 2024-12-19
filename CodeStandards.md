## Code Standards
For effective version control of **GLUCOSE**, it is necessary to define the format and numbering rules of the project. Here is an approach that can be used:

---

### **1. Version numbering format (Semantic Versioning)**
We use **semantic versioning (SemVer)** in the format **`MAJOR.MINOR.PATCH`**, where:

- **MAJOR** — the main version number. Increases with the introduction of major changes that are **incompatible with previous versions**. For example, rewriting the kernel or deleting systems.  
- **MINOR** — the number of the minor version. Increases with the addition of **new functionality** that is compatible with the current version. For example, adding a new inventory system or quests.  
- **PATCH** — the number of fixes. Increases when making **minor fixes and improvements** that do not affect compatibility. For example, bugfixes or code optimization.  

Examples:
- `1.0.0` is the first stable version of the framework.  
- `1.1.0` — added a new system (for example, inventory).  
- `1.1.1` — fixed bugs in the inventory system.  
- `2.0.0` — major changes (incompatible architecture).
---

### **2. Version Release Rules**

1. **Main stages of release**:
- **Alpha (alpha)**: Version with experimental features, not stable for release. Format: `1.0.0-alpha.1'.
- **Beta**: A version in which the functions have already been defined, but active testing is underway. Format: `1.0.0-beta.1'.
- **Release Candidate (RC)**: A potential final version ready for release. Format: `1.0.0-rc.1'.
- **Stable**: Official stable version. Format: `1.0.0'.  

2. **Update Rules**:
- **PATCH**:
- Minor bug fixes.  
     - Improved performance without changing functionality.  
   - **MINOR**:
- Adding a new system or extending an existing one.  
     - Backward compatibility is maintained.  
   - **MAJOR**:
- Incompatible changes or refactoring of the system.  
     - Complete redesign of the core or project structures.  

3. **Sample release cycle**:
-**Alpha**: Testing in the `development` branch.  
   - **Beta**: Testing via Pull Request in `main'.  
   - **Release**: After successful testing of **Beta**, the stable version gets into the `main` branch.

---

### **3. Branching principles for versions**

1. **Main branches**:
- `main` is the current stable version.  
   - `development' — active development.  

2. **Features and fixes**:  
   Use **git-flow**:
- `feature/feature-name` — branch for the new feature.  
   - `bugfix/bug-name` is a bug—fixing branch.  
   - `release/x.x.x` — preparation of a stable release.

---

### **4. Commit Rules (Convention)**  

Use **conventional commits** to make commits clear and structured:  

Format:
``
<type>: <description>
``
- **type**:
- `feat` — new functionality.  
  - `fix` — error correction.  
  - `refactor' — code refactoring.  
  - `docs' — updating documentation.  
  - `style' — format changes (not affecting the code).  
  - `test` — adding tests.  
  - `chore` — dependency updates or service changes.  

Example:  
- `feat: add inventory grid system`  
- `fix: resolve crash when loading inventory`  
- `refactor: optimize quest system logic`  

---

### **5. Tags and releases on GitHub**

- Use **tags** to mark releases:
- `v1.0.0`, `v1.1.0-beta`, etc
. - In GitHub releases, specify:
- **Description of changes** (changelog).  
  - **Links to Pull Requests** and **issues** that have been closed. 

---

### **The final structure**:

- **Numbering**: `MAJOR.MINOR.PATCH` with Alpha/Beta/RC support.  
- **Branching**: `main`, `development`, `feature/`, `bugfix/`, `release/'.  
- **Commits**: `conventional commits'.  
- **Tags and Releases**: Use GitHub for official versions.

These rules will help you keep your project clean, manage updates efficiently, and make code refactoring easier.
