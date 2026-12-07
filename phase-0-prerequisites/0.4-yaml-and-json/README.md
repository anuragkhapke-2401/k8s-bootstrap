# 0.4 YAML and JSON

Every Kubernetes object is described in YAML (the API itself speaks JSON).

## What to learn

### YAML syntax
- **Maps:** `key: value`
- **Lists:** `- item`
- **Nesting:** indentation with **spaces only** (2 per level); tabs are invalid.
- **Scalars:** strings, numbers, booleans, null. Quote when needed (`"true"`, `"123"`, `"yes"`), since YAML 1.1 parsers treat `yes/no/on/off` as booleans.
- **Multi-line strings:** `|` (keep newlines) and `>` (fold newlines), `|-` and `>-` (strip the trailing newline).
- **Comments:** `# comment`
- **Multiple documents:** separate with `---` (one file can hold many Kubernetes objects).
- **Anchors and aliases:** `&name`, `*name`, merge key `<<:` (not supported everywhere).

### JSON syntax
Objects `{}`, arrays `[]`, strict double quotes, no comments, no trailing commas. YAML is a superset of JSON.

### Reading Kubernetes-shaped YAML
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: demo
  labels:
    app: demo
spec:
  containers:
    - name: web
      image: nginx:1.27
      ports:
        - containerPort: 80
```
Know the four top-level fields: `apiVersion`, `kind`, `metadata`, `spec`.

### Tools
- `jq`: `.key`, `.[]`, `select()`, `map()`, `-r`
- `yq`: `yq '.spec.containers[0].image' file.yaml`, `yq -o=json`, `yq -i` for in-place edits
- `yamllint`, and VS Code YAML extension with Kubernetes schema
- Online validators (e.g. yamllint.com)

### Common pitfalls
- Mixed tabs and spaces.
- Wrong indentation silently changing the structure (a list under the wrong key).
- Unquoted values like `1.10` (becomes `1.1`) or `on`.
- Colons inside strings.
- Forgetting the `-` for a list item.

## Practice
1. Write a YAML file describing yourself (name, skills list, nested address) and validate it with `yamllint`.
2. Convert it to JSON and back: `yq -o=json file.yaml > file.json` and `yq -P file.json > file2.yaml`.
3. Use `jq` to extract all names from a JSON array of objects.
4. Write a multi-document YAML file with two entries separated by `---`.
5. Intentionally break the indentation, and read the parser error.
6. Use `|` and `>` for a multi-line string and print the result with `yq`.

## Checklist
- [ ] Can write nested maps and lists without errors
- [ ] Can explain `|` vs `>`
- [ ] Can spot a YAML boolean-quoting bug
- [ ] Can query a value with `yq` and `jq`
- [ ] Can read a Pod manifest and point to each field's purpose

## Resources
- https://yaml.org/spec/1.2.2
- https://learnxinyminutes.com/docs/yaml
- https://jqlang.github.io/jq/manual
- https://mikefarah.gitbook.io/yq
