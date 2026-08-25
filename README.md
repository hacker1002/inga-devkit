# inga-devkit

Team security baseline cho mọi repo: secret scan (gitleaks) ở pre-commit + CI, quy ước env/key, runbook onboarding & xử lý lộ key.
Repo này là **nguồn duy nhất** của config; mỗi repo dự án chỉ chứa bản copy do `inga-devkit apply` ghi ra.

```
baseline/
  .gitleaks.toml                 rules + allowlist
  .pre-commit-config.yaml        hook local: gitleaks (staged) + private-key + large-file + merge-conflict
  workflows/secret-scan.yml      GitHub Actions: gitleaks trên commit mới + guard .env.example chỉ chứa placeholder
  gitignore.base                 mẫu .gitignore cho repo mới
bin/inga-devkit                  tools | apply | check | scan   (chạy từ trong repo; mặc định thư mục hiện tại)
                                 apply còn SINH .github/dependabot.yml theo manifest có trong repo (uv / npm / github-actions)
```

## Cài đặt (1 lần / máy)

```bash
git clone git@github.com:hacker1002/inga-devkit.git        # clone cạnh các repo dự án (trong workspace) hoặc bất kỳ đâu
ln -sf "$PWD/inga-devkit/bin/inga-devkit" ~/.local/bin/inga-devkit   # đảm bảo ~/.local/bin trong PATH
inga-devkit tools        # cài gitleaks + pre-commit (uv / pipx / brew — không cần sudo)
```

Yêu cầu: `git`, `curl`, và một trong `uv` / `pipx` / `brew` (để cài pre-commit). Không cần Go, không cần Python global.

## 1. Nguyên tắc bất biến

1. **Secret không bao giờ vào git** — kể cả repo private, kể cả "chỉ là key dev". Repo private hôm nay có thể public ngày mai.
2. **`.env.example` là contract** — commit tên biến + placeholder (`change-me-*`, `your-*`), không bao giờ commit giá trị thật. `.env` luôn gitignored.
3. **Frontend là vùng công khai** — provider key (Gemini/Vertex, Replicate, Anthropic, LangSmith…), truy cập DB, logic tính tiền sống ở backend. FE chỉ gọi backend của mình.
4. **`main` luôn deploy được** — việc lớn tách nhánh, merge qua PR khi CI xanh. Không force-push `main`.
5. **Lockfile luôn commit** (`uv.lock`, `package-lock.json`). Asset pipeline (ảnh, render, export nặng) để ở object storage, không vào git.

## 2. Ba tầng bảo vệ secret

| Tầng | Chạy khi | Phạm vi | Vai trò |
|---|---|---|---|
| `inga-devkit scan` trong repo (gitleaks full-history) | **1 lần** khi bật baseline hoặc thêm repo mới | toàn bộ history | dọn nợ quá khứ |
| pre-commit hook | mỗi `git commit` | chỉ staged diff, <1s | chống lỡ tay |
| CI `Secret Scan` | mỗi push / PR | chỉ commit mới trong push + `.env.example` guard | **lớp có thẩm quyền** — chạy kể cả khi dev bỏ hook |

Hook local không thấy secret đã lọt ở commit trước (`--no-verify`) — CI bắt. Hook local **chỉ** chạy gitleaks + detect-private-key + large-file (>2 MB) + merge-conflict. Test/lint chạy ở CI, không ở hook.

Bỏ qua hook (`SKIP=check-added-large-files git commit …`) chỉ được phép cho fixture ảnh hợp lệ. **Không bao giờ** `SKIP=gitleaks`.

## 3. Runbook A — Dev mới

```bash
# cài devkit (mục "Cài đặt" ở trên), rồi với mỗi repo được giao:
git clone git@github.com:<org>/<repo>.git
cd <repo>
inga-devkit apply ./      # hoặc `inga-devkit apply` (mặc định thư mục hiện tại)
```

`apply` là idempotent: ghi/cập nhật 3 file baseline + sinh `.github/dependabot.yml` (**chỉ security updates**, gộp 1 PR; version updates tắt), `pre-commit install`, tạo `.env` từ `.env.example` nếu chưa có. Thêm `package.json`/`pyproject.toml` mới (kể cả thư mục con cấp 1) → chạy lại `apply`. Repo đã có baseline → chỉ cài hook.

Checklist:
- [ ] `inga-devkit apply` in `hook <repo> (pre-commit installed)` ở mọi repo mình làm.
- [ ] Xin **key dev** từ owner qua kênh riêng (DM 1:1 — không chat nhóm, không email thường). Điền vào `.env`. Xem §5.
- [ ] `pre-commit run --all-files` (trong repo) → xanh.
- [ ] Đọc `README.md` (+ `CLAUDE.md` nếu có) của repo mình làm.

## 4. Runbook B — Repo mới

1. Tạo repo **private** trong org.
2. Commit đầu tiên — **trước** khi có code: `.gitignore` (bắt đầu từ `baseline/gitignore.base`), `.env.example`, `README.md`.
3. `cd <repo> && inga-devkit apply` → commit `.gitleaks.toml`, `.pre-commit-config.yaml`, `.github/workflows/secret-scan.yml`, `.github/dependabot.yml`.
4. `inga-devkit scan` (trong repo) → phải sạch.
5. GitHub UI (org owner): ruleset `main` — require PR, require status check `Secret Scan` (+ `ci` nếu có), block force-push. **Bật Dependabot alerts + security updates** (Settings → Code security) — `dependabot.yml` chỉ gộp PR, không tự bật cảnh báo.
6. Thêm CI test/build (`ci.yml`) theo mẫu repo cùng stack (Python: `uv sync --frozen` + `pytest`; Node: `npm ci` + typecheck + lint + test + build).
7. Nếu deploy: secret prod đặt trên server (file env ngoài git), script deploy cảnh báo biến có trong `.env.example` nhưng thiếu trên server.

## 5. Quy ước env & key

| Tier | Nơi sống | Ai quản |
|---|---|---|
| **local** | `.env` mỗi repo (gitignored) | từng dev; key dev do owner cấp |
| **CI** | GitHub Actions secrets — chỉ khi test cần upstream thật | owner |
| **prod** | server (env file ngoài git / secret manager của platform) | owner |

- Mỗi provider key tạo **riêng theo môi trường**, đặt tên trên console provider: `inga-{service}-{dev|prod}`. Lộ key dev không ảnh hưởng prod; đốt quota dev không ảnh hưởng khách.
- DB dev (local hoặc project riêng) tách hẳn DB prod. **`.env` dev không bao giờ chứa URL/key của DB prod.**
- Thêm biến mới → thêm vào `.env.example` **cùng commit** với code dùng nó, kèm comment tier (`# prod: server env`, `# dev-only`). Biến tên có `KEY|SECRET|TOKEN|PASSWORD` phải để rỗng hoặc placeholder (`change-me-*`, `your-*`, `dev-*`…) — CI fail nếu không.

## 6. Runbook C — Nghi ngờ lộ key

1. **Rotate ngay** trên console provider (tạo key mới → cập nhật env prod → restart service → xoá key cũ). Xoá file khỏi git **không** đủ — key đã nằm trong history/clone/cache.
2. Mỗi repo dự án giữ bảng *key → console → service cần restart* trong README/docs của nó; devkit không liệt kê key cụ thể.
3. Báo owner; ghi changelog (ngày, key nào, đã rotate).
4. Repo private bị public nhầm: chuyển private lại **rồi** rotate mọi key từng xuất hiện trong history, kể cả đã xoá.
5. Rewrite history (`git filter-repo`) chỉ khi repo chưa được clone rộng; rotate vẫn bắt buộc.

## 7. Bảo trì baseline

- Sửa config **chỉ** trong `baseline/` của repo này → commit → mọi người `git pull` trong clone inga-devkit → `cd <repo> && inga-devkit apply` → commit `chore: sync security baseline`.
- `inga-devkit check` (trong repo) báo drift (exit 1) — dùng trước khi release. Nhiều repo một lượt: `inga-devkit check repo-a repo-b`.
- Mỗi quý: bump `rev` pre-commit-hooks trong `baseline/.pre-commit-config.yaml` và `GITLEAKS_VERSION` ở **2 chỗ**: `bin/inga-devkit` + `baseline/workflows/secret-scan.yml` (Dependabot không cover).
- Allowlist gitleaks: thêm path/regex mới phải kèm lý do trong comment; không allowlist theo rule id.
- Backup: DB prod + blob storage backup ngoài server, **restore drill mỗi quý**.

## 8. Việc làm tay trên GitHub (org owner)

- [ ] Ruleset `main` cho mọi repo: require PR + status check `Secret Scan` + block force-push.
- [ ] **Dependabot alerts + Dependabot security updates** bật ở org level (Settings → Code security → enable for all repos). Đây là phần quan trọng; `dependabot.yml` chỉ gộp các PR bảo mật thành 1 và tắt version updates.
- [ ] Xác nhận visibility mọi repo = private.
- [ ] GitHub secret scanning + push protection — bật nếu plan có.

## Ghi chú kỹ thuật

- Hook gitleaks dùng `repo: local` + `language: system` gọi binary đã cài — hook upstream `gitleaks/gitleaks` build từ Go source lần đầu (nhiều phút, cần Go), không phù hợp cho team.
- CI `secret-scan.yml` chạy **binary gitleaks trực tiếp** (MIT) — không dùng `gitleaks/gitleaks-action` vì action đó đòi license trả phí cho repo thuộc organization. Cần `fetch-depth: 0` để scan range `base..head` của push/PR; branch mới / thiếu base → full history.
