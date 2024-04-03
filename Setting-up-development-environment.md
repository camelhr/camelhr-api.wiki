- Install and configure golang
- Install VS Code
- Configure VS Code for frontend development
  - Create `Golang.code-profile` file with below content
    ```
    {"name":"Golang","extensions":"[{\"identifier\":{\"id\":\"golang.go\",\"uuid\":\"d6f6cfea-4b6f-41f4-b571-6ad2ab7918da\"},\"displayName\":\"Go\"},{\"identifier\":{\"id\":\"streetsidesoftware.code-spell-checker\",\"uuid\":\"f6dbd813-b0a0-42c1-90ea-10dde9d925a7\"},\"displayName\":\"Code Spell Checker\"}]"}
    ```
    - Import `Golang.code-profile` to VS Code using `Settings > Profiles > Import Profile` option
    - Switch to `Golang` profile from `Settings > Profiles > Golang`
    - Open command palette `CMD+SHIFT+P` and run `Go: Install/Update Tools` command. Select all tools and click ok button