# Repo Dashboard: tài liệu dựng lại dự án

Tài liệu này chứa toàn bộ 39 file nguồn của dự án `repo-dashboard`, đúng nội dung như trên máy gốc. Làm theo các bước bên dưới là dựng lại được dự án giống hệt.

## Dự án làm gì

Dashboard Angular hiển thị toàn bộ repository của tài khoản GitHub `Sylphvo`:

- **Trang chủ**: lưới danh mục theo ngôn ngữ chính (Python, TypeScript...), bên dưới là thẻ từng repository (tên và mô tả, tối đa 4 thẻ mỗi hàng).
- **Trang danh mục**: canvas dạng sơ đồ với node danh mục nối tới các node repository, bảng bên phải có ô tìm kiếm.
- **Trang repository**: cùng bố cục, node là thư mục và tệp; bấm thư mục để đi sâu vào, bấm tệp để xem nội dung.

Các phần chính:

- `tools/sync-repos.mjs`: clone nông (`--depth 1`) mọi repository vào `repos/` và ghi `data/repos.json`. Chạy lại được nhiều lần: repo đã xong được giữ, repo dở được clone lại, mỗi repo thử tối đa 3 lần.
- `tools/server.mjs`: API cục bộ chỉ đọc ở cổng 4310 (danh sách repo, cây thư mục, nội dung tệp), chặn đường dẫn ra ngoài repo và thư mục `.git`.
- `tools/dev.mjs`: chạy API và `ng serve` cùng lúc; `proxy.conf.json` chuyển `/api` từ cổng 4200 sang 4310.

## Có đầy đủ không

Có. Mọi file nguồn và cấu hình đều nằm trong tài liệu này, kể cả `favicon.ico` (dạng base64). Những thứ không nằm trong tài liệu đều được tạo lại tự động:

| Không có trong tài liệu | Tạo lại bằng |
| --- | --- |
| `node_modules/` | `yarn install` |
| `yarn.lock` | `yarn install` tạo mới. Phiên bản thư viện có thể nhỉnh hơn một chút nhưng vẫn trong Angular 22.x theo `package.json`. |
| `repos/` (106 repo đã clone) | `yarn sync` tải lại từ GitHub |
| `data/repos.json` | `yarn sync` |

## Yêu cầu trên máy mới

- Node.js 22.15 trở lên (script sync dùng cờ `--use-system-ca`).
- Git.
- Yarn 1: chạy `corepack enable` một lần. Có thể dùng npm thay yarn, khi đó gõ `npm install` và `npm run <tên lệnh>`.
- Khoảng 20 GB trống cho các repo được clone.

## Các bước dựng lại

1. Chép file `REBUILD.md` này sang máy mới, đặt vào một thư mục trống.

2. Trong cùng thư mục, tạo file `restore.mjs` với nội dung sau:

```js
// Recreates the project files from REBUILD.md.
// Usage: node restore.mjs REBUILD.md repo-dashboard
import { mkdirSync, readFileSync, writeFileSync } from 'node:fs';
import path from 'node:path';

const [docPath, targetDir] = process.argv.slice(2);
if (!docPath || !targetDir) {
  console.error('Usage: node restore.mjs REBUILD.md <target-folder>');
  process.exit(1);
}

// \x60 is the backtick character. It is written this way so that this script can itself
// be stored inside the document without clashing with the block delimiter.
const FENCE = '\x60'.repeat(5);
const HEADING = /^### \x60([^\x60]+)\x60$/;

const lines = readFileSync(docPath, 'utf8').split(/\r?\n/);
const root = path.resolve(targetDir);
let count = 0;

for (let i = 0; i < lines.length; i++) {
  const heading = HEADING.exec(lines[i]);
  if (!heading) continue;
  const file = heading[1];

  const start = lines.findIndex((line, n) => n > i && line.startsWith(FENCE));
  const end = start < 0 ? -1 : lines.findIndex((line, n) => n > start && line === FENCE);
  if (end < 0) throw new Error('Unclosed block for ' + file);

  // Never write outside the target folder.
  const target = path.resolve(root, file);
  if (!target.startsWith(root + path.sep)) throw new Error('Unsafe path: ' + file);

  const body = lines.slice(start + 1, end);
  const isBinary = lines[start] === FENCE + 'base64';
  const data = isBinary
    ? Buffer.from(body.join(''), 'base64')
    : body.length
      ? body.join('\n') + '\n'
      : '';

  mkdirSync(path.dirname(target), { recursive: true });
  writeFileSync(target, data);
  count++;
  i = end;
}

console.log('Restored ' + count + ' files into ' + root);
```

3. Tách các file ra thư mục `repo-dashboard`:

   ```
   node restore.mjs REBUILD.md repo-dashboard
   ```

   Lệnh in ra `Restored {{FILE_COUNT}} files`.

4. Cài thư viện và kiểm tra:

   ```
   cd repo-dashboard
   yarn install
   yarn build
   yarn test --watch=false
   ```

5. Clone toàn bộ repository (mất từ vài phút đến vài giờ tuỳ mạng):

   ```
   yarn sync
   ```

   Muốn lấy cả repo private thì đặt biến môi trường `GITHUB_TOKEN` (Personal Access Token có quyền đọc repo) trước khi chạy. Nếu có repo lỗi, chạy lại `yarn sync`.

6. Chạy dashboard:

   ```
   yarn dev
   ```

   Mở http://localhost:4200.

## Đưa lên GitHub

Tạo một repo trống tại https://github.com/new (không tick README hay .gitignore), rồi trong thư mục `repo-dashboard`:

```
git init
git add .
git commit -m "Repo dashboard"
git branch -M main
git remote add origin https://github.com/Sylphvo/<tên-repo>.git
git push -u origin main
```

`repos/` và `data/` đã có trong `.gitignore` nên không bị đẩy lên.

## Tuỳ chọn: cấu hình VS Code / Kiro

Nếu mở thư mục cha của `repo-dashboard` trong IDE, tạo `.vscode/settings.json` ở thư mục cha với nội dung dưới đây. Nó giúp IDE không quét, tự fetch và tìm kiếm trong hơn 100 repo đã clone (trên máy gốc, IDE tự fetch các repo này và làm chậm việc clone).

```json
{
  "git.repositoryScanIgnoredFolders": ["node_modules", "repos"],
  "files.watcherExclude": { "**/repo-dashboard/repos/**": true },
  "search.exclude": { "**/repo-dashboard/repos": true }
}
```

## Cập nhật tài liệu này

Sau khi sửa code, chạy `node tools/make-rebuild-doc.mjs` để tạo lại `REBUILD.md` từ các file hiện tại.

## Toàn bộ file nguồn

Mỗi mục bên dưới là một file: tiêu đề là đường dẫn, khối code là nội dung. Không sửa tay các khối này, vì `restore.mjs` đọc chúng.

### `.editorconfig`

`````text
# Editor configuration, see https://editorconfig.org
root = true

[*]
charset = utf-8
indent_style = space
indent_size = 2
insert_final_newline = true
trim_trailing_whitespace = true

[*.ts]
quote_type = single
ij_typescript_use_double_quotes = false

[*.md]
max_line_length = off
trim_trailing_whitespace = false
`````

### `.gitignore`

`````text
# See https://docs.github.com/get-started/getting-started-with-git/ignoring-files for more about ignoring files.

# Compiled output
/dist
/tmp
/out-tsc
/bazel-out

# Cloned repositories and their generated manifest (yarn sync)
/repos
/data

# Node
/node_modules
npm-debug.log
yarn-error.log

# IDEs and editors
.idea/
.project
.classpath
.c9/
*.launch
.settings/
*.sublime-workspace

# Visual Studio Code
.vscode/*
!.vscode/settings.json
!.vscode/tasks.json
!.vscode/launch.json
!.vscode/extensions.json
!.vscode/mcp.json
.history/*

# Miscellaneous
/.angular/cache
.sass-cache/
/connect.lock
/coverage
/libpeerconnection.log
testem.log
/typings
__screenshots__/

# System files
.DS_Store
Thumbs.db
`````

### `.prettierrc`

`````text
{
  "printWidth": 100,
  "singleQuote": true,
  "overrides": [
    {
      "files": "*.html",
      "options": {
        "parser": "angular"
      }
    }
  ]
}
`````

### `.vscode/extensions.json`

`````json
{
  // For more information, visit: https://go.microsoft.com/fwlink/?linkid=827846
  "recommendations": ["angular.ng-template"]
}
`````

### `.vscode/launch.json`

`````json
{
  // For more information, visit: https://go.microsoft.com/fwlink/?linkid=830387
  "version": "0.2.0",
  "configurations": [
    {
      "name": "ng serve",
      "type": "chrome",
      "request": "launch",
      "preLaunchTask": "npm: start",
      "url": "http://localhost:4200/"
    },
    {
      "name": "ng test",
      "type": "chrome",
      "request": "launch",
      "preLaunchTask": "npm: test",
      "url": "http://localhost:9876/debug.html"
    }
  ]
}
`````

### `.vscode/tasks.json`

`````json
{
  // For more information, visit: https://go.microsoft.com/fwlink/?LinkId=733558
  "version": "2.0.0",
  "tasks": [
    {
      "type": "npm",
      "script": "start",
      "isBackground": true,
      "problemMatcher": {
        "owner": "typescript",
        "pattern": "$tsc",
        "background": {
          "activeOnStart": true,
          "beginsPattern": {
            "regexp": "Changes detected"
          },
          "endsPattern": {
            "regexp": "bundle generation (complete|failed)"
          }
        }
      }
    },
    {
      "type": "npm",
      "script": "test",
      "isBackground": true,
      "problemMatcher": {
        "owner": "typescript",
        "pattern": "$tsc",
        "background": {
          "activeOnStart": true,
          "beginsPattern": {
            "regexp": "Changes detected"
          },
          "endsPattern": {
            "regexp": "bundle generation (complete|failed)"
          }
        }
      }
    }
  ]
}
`````

### `README.md`

`````md
# RepoDashboard

This project was generated using [Angular CLI](https://github.com/angular/angular-cli) version 22.3.0.

## Development server

To start a local development server, run:

```bash
ng serve
```

Once the server is running, open your browser and navigate to `http://localhost:4200/`. The application will automatically reload whenever you modify any of the source files.

## Code scaffolding

Angular CLI includes powerful code scaffolding tools. To generate a new component, run:

```bash
ng generate component component-name
```

For a complete list of available schematics (such as `components`, `directives`, or `pipes`), run:

```bash
ng generate --help
```

## Building

To build the project run:

```bash
ng build
```

This will compile your project and store the build artifacts in the `dist/` directory. By default, the production build optimizes your application for performance and speed.

## Running unit tests

To execute unit tests with the [Vitest](https://vitest.dev/) test runner, use the following command:

```bash
ng test
```

## Running end-to-end tests

For end-to-end (e2e) testing, run:

```bash
ng e2e
```

Angular CLI does not come with an end-to-end testing framework by default. You can choose one that suits your needs.

## Additional Resources

For more information on using the Angular CLI, including detailed command references, visit the [Angular CLI Overview and Command Reference](https://angular.dev/tools/cli) page.
`````

### `angular.json`

`````json
{
  "$schema": "./node_modules/@angular/cli/lib/config/schema.json",
  "version": 1,
  "cli": {
    "packageManager": "yarn",
    "analytics": false
  },
  "newProjectRoot": "projects",
  "projects": {
    "repo-dashboard": {
      "projectType": "application",
      "schematics": {
        "@schematics/angular:component": {
          "style": "scss"
        }
      },
      "root": "",
      "sourceRoot": "src",
      "prefix": "app",
      "architect": {
        "build": {
          "builder": "@angular/build:application",
          "options": {
            "browser": "src/main.ts",
            "polyfills": [
              "zone.js"
            ],
            "tsConfig": "tsconfig.app.json",
            "inlineStyleLanguage": "scss",
            "assets": [
              {
                "glob": "**/*",
                "input": "public"
              }
            ],
            "styles": [
              "src/styles.scss"
            ]
          },
          "configurations": {
            "production": {
              "budgets": [
                {
                  "type": "initial",
                  "maximumWarning": "500kB",
                  "maximumError": "1MB"
                },
                {
                  "type": "anyComponentStyle",
                  "maximumWarning": "4kB",
                  "maximumError": "8kB"
                }
              ],
              "outputHashing": "all"
            },
            "development": {
              "optimization": false,
              "extractLicenses": false,
              "sourceMap": true
            }
          },
          "defaultConfiguration": "production"
        },
        "serve": {
          "builder": "@angular/build:dev-server",
          "options": {
            "proxyConfig": "proxy.conf.json"
          },
          "configurations": {
            "production": {
              "buildTarget": "repo-dashboard:build:production"
            },
            "development": {
              "buildTarget": "repo-dashboard:build:development"
            }
          },
          "defaultConfiguration": "development"
        },
        "test": {
          "builder": "@angular/build:unit-test"
        }
      }
    }
  }
}
`````

### `package.json`

`````json
{
  "name": "repo-dashboard",
  "version": "0.0.0",
  "scripts": {
    "ng": "ng",
    "start": "ng serve",
    "dev": "node tools/dev.mjs",
    "api": "node tools/server.mjs",
    "sync": "node --use-system-ca tools/sync-repos.mjs",
    "build": "ng build",
    "watch": "ng build --watch --configuration development",
    "test": "ng test"
  },
  "private": true,
  "packageManager": "yarn@1.22.22",
  "dependencies": {
    "@angular/common": "^22.3.0",
    "@angular/compiler": "^22.3.0",
    "@angular/core": "^22.3.0",
    "@angular/forms": "^22.3.0",
    "@angular/platform-browser": "^22.3.0",
    "@angular/router": "^22.3.0",
    "rxjs": "~7.8.0",
    "tslib": "^2.3.0",
    "zone.js": "~0.16.0"
  },
  "devDependencies": {
    "@angular/build": "^22.3.0",
    "@angular/cli": "^22.3.0",
    "@angular/compiler-cli": "^22.3.0",
    "jsdom": "^31.0.0",
    "prettier": "^3.8.1",
    "typescript": "~6.0.2",
    "vitest": "^5.0.0"
  }
}
`````

### `proxy.conf.json`

`````json
{
  "/api": {
    "target": "http://127.0.0.1:4310",
    "secure": false
  }
}
`````

### `public/favicon.ico`

`````base64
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
AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA
AAAAAAAAAAAAAAAAAAAAAAAAAH8b8zcAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA
AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA
AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA7RKOJgAAAAAAAAAAAAAAAAAAAAAAAAAAUw7yEoMg8L8AAAAAAAAAAAAA
AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA
AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA
8A+JmfAKiAgAAAAAAAAAAAAAAAAAAAAAew/kKpYl9P1xF+4tAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA
AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA
AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAADpEZUa7wuA+ekRlRoAAAAAAAAAAAAAAAAAAAAAYhDuRpsn9f+D
HfOvAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA
AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA
AAAAAADyCHmM8Al+//MGeSoAAAAAAAAAAAAAAAAAAAAAex3xWZsn9f+WJfT9fxnwGQAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA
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
4QAA48cAAPvfAAA=
`````

### `src/app/app.config.ts`

`````ts
import { provideHttpClient } from '@angular/common/http';
import { ApplicationConfig, provideBrowserGlobalErrorListeners, provideZoneChangeDetection } from '@angular/core';
import { provideRouter, withComponentInputBinding } from '@angular/router';
import { routes } from './app.routes';

export const appConfig: ApplicationConfig = {
  providers: [
    provideBrowserGlobalErrorListeners(),
    provideZoneChangeDetection({ eventCoalescing: true }),
    provideRouter(routes, withComponentInputBinding()),
    provideHttpClient(),
  ]
};
`````

### `src/app/app.html`

`````html
<div class="frame">
  <aside class="rail">
    <svg class="logo" viewBox="0 0 24 24" width="26" height="26" fill="currentColor" aria-hidden="true">
      <path d="M3 18 7 6h3.2l-4 12z" />
      <path d="M9.4 18l4-12h3.2l-4 12z" />
      <path d="M17.6 6H21v12h-3.4z" />
    </svg>

    <a
      class="rail-btn"
      routerLink="/"
      routerLinkActive="active"
      [routerLinkActiveOptions]="{ exact: true }"
      title="Danh mục"
      aria-label="Danh mục"
    >
      <app-icon name="home" />
    </a>

    @if (store.manifest(); as m) {
      <a
        class="rail-btn"
        [href]="m.owner.htmlUrl"
        target="_blank"
        rel="noopener"
        title="Trang GitHub"
        aria-label="Trang GitHub"
      >
        <app-icon name="external" />
      </a>
      <span class="spacer"></span>
      <img class="avatar" [src]="m.owner.avatarUrl" [alt]="m.owner.login" [title]="m.owner.login" />
    }
  </aside>

  <div class="content">
    @switch (store.state()) {
      @case ('loading') {
        <p class="state">Đang tải dữ liệu…</p>
      }
      @case ('error') {
        <div class="state">
          <strong>Chưa tải được danh sách repository.</strong>
          <p>
            Chạy <code>yarn sync</code> để clone repository, sau đó mở lại bằng
            <code>yarn dev</code>.
          </p>
        </div>
      }
      @default {
        <router-outlet />
      }
    }
  </div>
</div>
`````

### `src/app/app.routes.ts`

`````ts
import { Routes } from '@angular/router';
import { CategoryPage } from './pages/category';
import { Home } from './pages/home';
import { RepoPage } from './pages/repo';

export const routes: Routes = [
  { path: '', component: Home },
  { path: 'category/:name', component: CategoryPage },
  { path: 'repo/:name', component: RepoPage },
  { path: '**', redirectTo: '' },
];
`````

### `src/app/app.scss`

`````scss
`````

### `src/app/app.spec.ts`

`````ts
import { provideHttpClient } from '@angular/common/http';
import { provideHttpClientTesting } from '@angular/common/http/testing';
import { TestBed } from '@angular/core/testing';
import { provideRouter } from '@angular/router';
import { App } from './app';

describe('App', () => {
  beforeEach(async () => {
    await TestBed.configureTestingModule({
      imports: [App],
      providers: [provideRouter([]), provideHttpClient(), provideHttpClientTesting()],
    }).compileComponents();
  });

  it('should create the app', () => {
    const fixture = TestBed.createComponent(App);
    expect(fixture.componentInstance).toBeTruthy();
  });
});
`````

### `src/app/app.ts`

`````ts
import { Component, inject } from '@angular/core';
import { RouterLink, RouterLinkActive, RouterOutlet } from '@angular/router';
import { RepoStore } from './core/repo-store';
import { Icon } from './shared/icon';

@Component({
  imports: [RouterOutlet, RouterLink, RouterLinkActive, Icon],
  selector: 'app-root',
  styleUrl: './app.scss',
  templateUrl: './app.html',
})
export class App {
  protected readonly store = inject(RepoStore);
}
`````

### `src/app/core/models.ts`

`````ts
export interface Repo {
  name: string;
  description: string | null;
  language: string | null;
  topics: string[];
  fork: boolean;
  private: boolean;
  stars: number;
  updatedAt: string;
  htmlUrl: string;
  cloned: boolean;
}

export interface Owner {
  login: string;
  avatarUrl: string;
  htmlUrl: string;
}

export interface Manifest {
  owner: Owner;
  syncedAt: string;
  repos: Repo[];
}

export interface Category {
  name: string;
  repos: Repo[];
}

export interface TreeEntry {
  name: string;
  type: 'dir' | 'file';
  size: number;
}

export interface FileView {
  path: string;
  size: number;
  kind: 'text' | 'image' | 'binary' | 'large' | 'error';
  content?: string;
}
`````

### `src/app/core/repo-store.ts`

`````ts
import { HttpClient } from '@angular/common/http';
import { Injectable, computed, inject, signal } from '@angular/core';
import { Category, FileView, Manifest, Repo, TreeEntry } from './models';

export const OTHER_CATEGORY = 'Khác';

/** A repository's category is its primary language. */
export function categoryOf(repo: Repo): string {
  return repo.language ?? OTHER_CATEGORY;
}

@Injectable({ providedIn: 'root' })
export class RepoStore {
  private readonly http = inject(HttpClient);

  readonly manifest = signal<Manifest | null>(null);
  readonly state = signal<'loading' | 'ready' | 'error'>('loading');
  readonly repos = computed(() => this.manifest()?.repos ?? []);

  readonly categories = computed<Category[]>(() => {
    const groups = new Map<string, Repo[]>();
    for (const repo of this.repos()) {
      const key = categoryOf(repo);
      groups.set(key, [...(groups.get(key) ?? []), repo]);
    }
    return [...groups]
      .map(([name, repos]) => ({ name, repos }))
      .sort((a, b) => b.repos.length - a.repos.length || a.name.localeCompare(b.name));
  });

  constructor() {
    this.http.get<Manifest>('/api/repos').subscribe({
      next: (manifest) => {
        this.manifest.set(manifest);
        this.state.set('ready');
      },
      error: () => this.state.set('error'),
    });
  }

  tree(repo: string, path: string) {
    return this.http.get<TreeEntry[]>('/api/tree', { params: { repo, path } });
  }

  file(repo: string, path: string) {
    return this.http.get<FileView>('/api/file', { params: { repo, path } });
  }

  rawUrl(repo: string, path: string): string {
    return `/api/raw?repo=${encodeURIComponent(repo)}&path=${encodeURIComponent(path)}`;
  }
}
`````

### `src/app/core/visual.ts`

`````ts
export type Tone = 'pink' | 'blue' | 'green' | 'violet' | 'gray' | 'dark';

export interface Badge {
  text: string;
  color: string;
}

const TONES: Tone[] = ['pink', 'blue', 'green', 'violet', 'gray'];

const LANGUAGES: Record<string, [string, string]> = {
  Python: ['Py', '#3572a5'],
  TypeScript: ['TS', '#3178c6'],
  JavaScript: ['JS', '#b8960b'],
  HTML: ['H5', '#e34c26'],
  CSS: ['CS', '#663399'],
  SCSS: ['SC', '#c6538c'],
  'C#': ['C#', '#178600'],
  'C++': ['C+', '#d6336c'],
  C: ['C', '#555555'],
  Java: ['Jv', '#b07219'],
  Kotlin: ['Kt', '#a97bff'],
  Go: ['Go', '#00a0c6'],
  Rust: ['Rs', '#a8623a'],
  PHP: ['PH', '#4f5d95'],
  Ruby: ['Rb', '#701516'],
  Swift: ['Sw', '#f05138'],
  Dart: ['Da', '#00a38f'],
  Vue: ['Vu', '#3a9e75'],
  Shell: ['Sh', '#5c8a2e'],
  'Jupyter Notebook': ['Nb', '#da5b0b'],
  Markdown: ['Md', '#4a5568'],
  Svelte: ['Sv', '#e0431b'],
  PowerShell: ['PS', '#012456'],
  Lua: ['Lu', '#000080'],
  SQL: ['SQ', '#b3590b'],
};

function hash(text: string): number {
  let h = 0;
  for (const ch of text) h = (h * 31 + ch.charCodeAt(0)) >>> 0;
  return h;
}

/** Stable pastel tone for a name, so the same item always gets the same colour. */
export function toneFor(key: string): Tone {
  return TONES[hash(key) % TONES.length];
}

export function langBadge(language: string): Badge {
  const known = LANGUAGES[language];
  if (known) return { text: known[0], color: known[1] };
  return { text: language.slice(0, 2), color: `hsl(${hash(language) % 360} 40% 42%)` };
}

export function monogram(name: string): Badge {
  const letters = name.replace(/[^A-Za-z0-9]/g, '').slice(0, 2).toUpperCase();
  return { text: letters || '?', color: `hsl(${hash(name) % 360} 42% 42%)` };
}

export function formatSize(bytes: number): string {
  if (bytes < 1024) return `${bytes} B`;
  if (bytes < 1024 * 1024) return `${(bytes / 1024).toFixed(1)} KB`;
  return `${(bytes / 1024 / 1024).toFixed(1)} MB`;
}
`````

### `src/app/pages/category.ts`

`````ts
import { Component, computed, inject, input, signal } from '@angular/core';
import { Router, RouterLink } from '@angular/router';
import { RepoStore } from '../core/repo-store';
import { langBadge, monogram, toneFor } from '../core/visual';
import { CategoryDock } from '../shared/category-dock';
import { FlowCanvas, FlowNode } from '../shared/flow-canvas';
import { Icon } from '../shared/icon';

@Component({
  selector: 'app-category-page',
  imports: [RouterLink, Icon, FlowCanvas, CategoryDock],
  host: { class: 'page' },
  template: `
    <section class="work">
      <app-category-dock [active]="name()" />
      @if (repos().length) {
        <app-flow-canvas [root]="root()" [nodes]="nodes()" (nodeOpen)="openRepo($event.id)" />
      } @else {
        <p class="state">Không có repository nào khớp.</p>
      }
      <div class="bar bar-left">
        <a class="pill" routerLink="/"><app-icon name="chevron-left" />Danh mục</a>
      </div>
    </section>

    <aside class="side">
      <label class="search">
        <app-icon name="search" />
        <input
          #q
          type="search"
          placeholder="Tìm repository"
          aria-label="Tìm repository"
          [value]="query()"
          (input)="query.set(q.value)"
        />
      </label>
      <div class="panel">
        @for (group of groups(); track group.title) {
          <details open>
            <summary>
              <app-icon name="chevron-right" />{{ group.title }}
              <span class="count">{{ group.repos.length }}</span>
            </summary>
            @for (r of group.repos; track r.name) {
              <a class="item" [routerLink]="['/repo', r.name]">
                <span class="item-icon"><app-icon [name]="r.fork ? 'fork' : 'folder'" /></span>
                <span class="item-text">
                  <strong>{{ r.name }}</strong>
                  <small>{{ r.description || 'Chưa có mô tả.' }}</small>
                </span>
              </a>
            }
          </details>
        }
      </div>
    </aside>
  `,
})
export class CategoryPage {
  readonly name = input.required<string>();

  private readonly store = inject(RepoStore);
  private readonly router = inject(Router);
  protected readonly query = signal('');

  protected readonly repos = computed(() => {
    const q = this.query().trim().toLowerCase();
    const all = this.store.categories().find((c) => c.name === this.name())?.repos ?? [];
    if (!q) return all;
    return all.filter(
      (r) => r.name.toLowerCase().includes(q) || r.description?.toLowerCase().includes(q),
    );
  });

  protected readonly groups = computed(() =>
    [
      { title: 'Repository gốc', repos: this.repos().filter((r) => !r.fork) },
      { title: 'Fork', repos: this.repos().filter((r) => r.fork) },
    ].filter((group) => group.repos.length > 0),
  );

  protected readonly root = computed<FlowNode>(() => ({
    id: `category:${this.name()}`,
    title: this.name(),
    subtitle: `${this.repos().length} repository`,
    tone: 'dark',
    badge: langBadge(this.name()),
  }));

  protected readonly nodes = computed<FlowNode[]>(() =>
    this.repos().map((r) => ({
      id: r.name,
      title: r.name,
      subtitle: !r.cloned ? 'Chưa clone' : r.fork ? 'Fork' : r.private ? 'Private' : 'Public',
      tone: toneFor(r.name),
      badge: monogram(r.name),
    })),
  );

  protected openRepo(name: string): void {
    this.router.navigate(['/repo', name]);
  }
}
`````

### `src/app/pages/home.ts`

`````ts
import { Component, computed, inject, signal } from '@angular/core';
import { RouterLink } from '@angular/router';
import { Category } from '../core/models';
import { RepoStore, categoryOf } from '../core/repo-store';
import { langBadge, toneFor } from '../core/visual';
import { Icon } from '../shared/icon';

@Component({
  selector: 'app-home',
  imports: [RouterLink, Icon],
  host: { class: 'page' },
  template: `
    <main class="home">
      <header class="home-head">
        <div>
          <h1>Danh mục</h1>
          <p>
            {{ store.repos().length }} repository · {{ store.categories().length }} danh mục, phân
            loại theo ngôn ngữ chính
          </p>
        </div>
        <label class="search">
          <app-icon name="search" />
          <input
            #q
            type="search"
            placeholder="Tìm danh mục hoặc repository"
            aria-label="Tìm danh mục hoặc repository"
            [value]="query()"
            (input)="query.set(q.value)"
          />
        </label>
      </header>

      <div class="cat-grid">
        @for (c of categories(); track c.name) {
          <a class="cat-card" [class]="'tone-' + tone(c.name)" [routerLink]="['/category', c.name]">
            <span class="badge" [style.background]="badge(c.name).color">{{ badge(c.name).text }}</span>
            <strong>{{ c.name }}</strong>
            <span class="cat-count">{{ c.repos.length }} repository</span>
            <small>{{ preview(c) }}</small>
          </a>
        }
      </div>

      <h2 class="section-title">
        Repository <span class="count">{{ repos().length }}</span>
      </h2>
      <div class="repo-grid">
        @for (r of repos(); track r.name) {
          <a
            class="cat-card"
            [class]="'tone-' + tone(categoryOf(r))"
            [routerLink]="['/repo', r.name]"
            [title]="categoryOf(r)"
          >
            <span class="badge" [style.background]="badge(categoryOf(r)).color">
              {{ badge(categoryOf(r)).text }}
            </span>
            <strong>{{ r.name }}</strong>
            <small>{{ r.description || 'Chưa có mô tả.' }}</small>
          </a>
        }
      </div>

      @if (!categories().length && !repos().length) {
        <p class="state">Không có danh mục hoặc repository nào khớp.</p>
      }
    </main>
  `,
})
export class Home {
  protected readonly store = inject(RepoStore);
  protected readonly query = signal('');
  protected readonly badge = langBadge;
  protected readonly tone = toneFor;
  protected readonly categoryOf = categoryOf;

  /** Repository cards use the badge and colour of their language, matching the cards above. */
  protected readonly repos = computed(() => {
    const q = this.query().trim().toLowerCase();
    if (!q) return this.store.repos();
    return this.store
      .repos()
      .filter(
        (r) =>
          r.name.toLowerCase().includes(q) ||
          r.description?.toLowerCase().includes(q) ||
          categoryOf(r).toLowerCase().includes(q),
      );
  });

  protected readonly categories = computed(() => {
    const q = this.query().trim().toLowerCase();
    if (!q) return this.store.categories();
    return this.store
      .categories()
      .filter(
        (c) =>
          c.name.toLowerCase().includes(q) || c.repos.some((r) => r.name.toLowerCase().includes(q)),
      );
  });

  protected preview(category: Category): string {
    const names = category.repos.slice(0, 3).map((r) => r.name);
    return category.repos.length > 3 ? `${names.join(', ')}…` : names.join(', ');
  }
}
`````

### `src/app/pages/repo.html`

`````html
<section class="work">
  <app-category-dock [active]="category()" />

  @if (tree(); as t) {
    @if (t.error) {
      <p class="state">Không đọc được thư mục này. Repository có thể chưa được clone.</p>
    } @else {
      <app-flow-canvas
        [root]="root()"
        [nodes]="nodes()"
        (nodeOpen)="open($event.id)"
        (rootOpen)="dir() ? up() : null"
      />
    }
  } @else {
    <p class="state">Đang tải…</p>
  }

  <div class="bar bar-left">
    <button type="button" class="pill" (click)="up()">
      <app-icon name="chevron-left" />{{ dir() ? 'Lên một cấp' : category() }}
    </button>
  </div>

  <nav class="bar bar-center pill crumbs" aria-label="Đường dẫn">
    @for (c of crumbs(); track c.path; let last = $last) {
      <button type="button" [class.current]="last" (click)="go(c.path)">{{ c.label }}</button>
      @if (!last) {
        <span>/</span>
      }
    }
    @if (hiddenCount() > 0) {
      <span class="count">+{{ hiddenCount() }} mục ở bảng bên phải</span>
    }
  </nav>

  @if (file(); as f) {
    <section class="viewer" role="dialog" [attr.aria-label]="f.path">
      <header>
        <app-icon name="file" />
        <strong>{{ f.path }}</strong>
        <small>{{ formatSize(f.size) }}</small>
        <button type="button" class="icon-btn" aria-label="Đóng" (click)="selected.set(null)">
          <app-icon name="x" />
        </button>
      </header>
      @switch (f.kind) {
        @case ('text') {
          <div class="code">
            <pre class="gutter" aria-hidden="true">{{ lineNumbers() }}</pre>
            <pre>{{ f.content }}</pre>
          </div>
        }
        @case ('image') {
          <div class="viewer-msg"><img [src]="rawUrl(f.path)" [alt]="f.path" /></div>
        }
        @case ('large') {
          <p class="viewer-msg">Tệp lớn hơn 512 KB nên không hiển thị ở đây.</p>
        }
        @case ('binary') {
          <p class="viewer-msg">Đây là tệp nhị phân, không hiển thị được dưới dạng văn bản.</p>
        }
        @default {
          <p class="viewer-msg">Không đọc được tệp này.</p>
        }
      }
    </section>
  }
</section>

<aside class="side">
  <label class="search">
    <app-icon name="search" />
    <input
      #q
      type="search"
      placeholder="Tìm trong thư mục này"
      aria-label="Tìm trong thư mục này"
      [value]="query()"
      (input)="query.set(q.value)"
    />
  </label>

  <div class="panel">
    @if (repo(); as r) {
      <details open>
        <summary><app-icon name="chevron-right" />Thông tin</summary>
        <div class="about">
          <p>{{ r.description || 'Chưa có mô tả.' }}</p>
          <p class="chips">
            <span>{{ category() }}</span>
            <span>★ {{ r.stars }}</span>
            @if (r.fork) {
              <span>Fork</span>
            }
            @if (r.private) {
              <span>Private</span>
            }
          </p>
          <small>Cập nhật {{ r.updatedAt | date: 'dd/MM/yyyy' }}</small>
        </div>
      </details>
    }

    @for (group of groups(); track group.title) {
      <details open>
        <summary>
          <app-icon name="chevron-right" />{{ group.title }}
          <span class="count">{{ group.entries.length }}</span>
        </summary>
        @for (e of group.entries; track e.name) {
          <button type="button" class="item" (click)="open(e.name)">
            <span class="item-icon"><app-icon [name]="e.type === 'dir' ? 'folder' : 'file'" /></span>
            <span class="item-text">
              <strong>{{ e.name }}</strong>
              <small>{{ e.type === 'dir' ? 'Thư mục' : formatSize(e.size) }}</small>
            </span>
          </button>
        }
      </details>
    }
  </div>

  @if (repo(); as r) {
    <a class="pill side-foot" [href]="r.htmlUrl" target="_blank" rel="noopener">
      <app-icon name="external" />Mở trên GitHub
    </a>
  }
</aside>
`````

### `src/app/pages/repo.ts`

`````ts
import { DatePipe } from '@angular/common';
import { Component, computed, effect, inject, input, signal, untracked } from '@angular/core';
import { toObservable, toSignal } from '@angular/core/rxjs-interop';
import { Router } from '@angular/router';
import { catchError, map, of, startWith, switchMap } from 'rxjs';
import { FileView, TreeEntry } from '../core/models';
import { OTHER_CATEGORY, RepoStore, categoryOf } from '../core/repo-store';
import { formatSize } from '../core/visual';
import { CategoryDock } from '../shared/category-dock';
import { FlowCanvas, FlowNode } from '../shared/flow-canvas';
import { Icon } from '../shared/icon';

/** The canvas shows at most this many entries; the side panel always lists all of them. */
const MAX_NODES = 60;

function joinPath(dir: string, name: string): string {
  return dir ? `${dir}/${name}` : name;
}

@Component({
  selector: 'app-repo-page',
  imports: [DatePipe, Icon, FlowCanvas, CategoryDock],
  host: { class: 'page', '(document:keydown.escape)': 'selected.set(null)' },
  templateUrl: './repo.html',
})
export class RepoPage {
  readonly name = input.required<string>();
  /** Current directory inside the repository, bound from the `path` query parameter. */
  readonly path = input<string>();

  private readonly store = inject(RepoStore);
  private readonly router = inject(Router);

  protected readonly formatSize = formatSize;
  protected readonly query = signal('');
  protected readonly selected = signal<string | null>(null);
  protected readonly dir = computed(() => this.path() ?? '');
  protected readonly repo = computed(() => this.store.repos().find((r) => r.name === this.name()));
  protected readonly category = computed(() => {
    const repo = this.repo();
    return repo ? categoryOf(repo) : OTHER_CATEGORY;
  });

  /** `null` while the directory listing is loading. */
  protected readonly tree = toSignal(
    toObservable(computed(() => ({ repo: this.name(), path: this.dir() }))).pipe(
      switchMap(({ repo, path }) =>
        this.store.tree(repo, path).pipe(
          map((entries) => ({ entries, error: false })),
          catchError(() => of({ entries: [] as TreeEntry[], error: true })),
          startWith(null),
        ),
      ),
    ),
    { initialValue: null },
  );

  protected readonly file = toSignal(
    toObservable(this.selected).pipe(
      switchMap((path) =>
        path === null
          ? of(null)
          : this.store
              .file(this.name(), path)
              .pipe(catchError(() => of<FileView>({ path, size: 0, kind: 'error' }))),
      ),
    ),
    { initialValue: null },
  );

  private readonly entries = computed(() => {
    const q = this.query().trim().toLowerCase();
    const all = this.tree()?.entries ?? [];
    return q ? all.filter((e) => e.name.toLowerCase().includes(q)) : all;
  });

  protected readonly groups = computed(() =>
    [
      { title: 'Thư mục', entries: this.entries().filter((e) => e.type === 'dir') },
      { title: 'Tệp', entries: this.entries().filter((e) => e.type === 'file') },
    ].filter((group) => group.entries.length > 0),
  );

  protected readonly hiddenCount = computed(() => Math.max(0, this.entries().length - MAX_NODES));

  protected readonly root = computed<FlowNode>(() => {
    const dir = this.dir();
    return {
      id: `${this.name()}:${dir}`,
      title: dir ? dir.split('/').pop()! : this.name(),
      subtitle: dir ? 'Lên một cấp' : 'Repository',
      tone: 'dark',
      icon: dir ? 'arrow-up' : 'folder',
    };
  });

  protected readonly nodes = computed<FlowNode[]>(() =>
    this.entries()
      .slice(0, MAX_NODES)
      .map((e) => ({
        id: e.name,
        title: e.name,
        subtitle: e.type === 'dir' ? 'Thư mục' : formatSize(e.size),
        tone: e.type === 'dir' ? 'blue' : 'gray',
        icon: e.type === 'dir' ? 'folder' : 'file',
      })),
  );

  protected readonly crumbs = computed(() => {
    const parts = this.dir() ? this.dir().split('/') : [];
    return [
      { label: this.name(), path: '' },
      ...parts.map((label, i) => ({ label, path: parts.slice(0, i + 1).join('/') })),
    ];
  });

  protected readonly lineNumbers = computed(() => {
    const file = this.file();
    if (file?.kind !== 'text') return '';
    const count = (file.content ?? '').split('\n').length;
    return Array.from({ length: count }, (_, i) => i + 1).join('\n');
  });

  constructor() {
    // Moving to another directory or repository closes the open file and clears the filter.
    effect(() => {
      this.name();
      this.dir();
      untracked(() => {
        this.selected.set(null);
        this.query.set('');
      });
    });
  }

  /** Opens an entry of the current directory: folders navigate, files open in the viewer. */
  protected open(entryName: string): void {
    const entry = this.entries().find((e) => e.name === entryName);
    if (!entry) return;
    const target = joinPath(this.dir(), entry.name);
    if (entry.type === 'dir') {
      this.go(target);
    } else {
      this.selected.set(target);
    }
  }

  protected go(path: string): void {
    this.router.navigate(['/repo', this.name()], { queryParams: path ? { path } : {} });
  }

  protected up(): void {
    const dir = this.dir();
    if (dir) {
      this.go(dir.split('/').slice(0, -1).join('/'));
    } else {
      this.router.navigate(['/category', this.category()]);
    }
  }

  protected rawUrl(path: string): string {
    return this.store.rawUrl(this.name(), path);
  }
}
`````

### `src/app/shared/category-dock.ts`

`````ts
import { Component, computed, inject, input } from '@angular/core';
import { RouterLink } from '@angular/router';
import { RepoStore } from '../core/repo-store';
import { langBadge } from '../core/visual';
import { Icon } from './icon';

const MAX_SHORTCUTS = 7;

/** Column of round shortcuts on the canvas: all categories, then the largest ones. */
@Component({
  selector: 'app-category-dock',
  imports: [RouterLink, Icon],
  template: `
    <nav class="dock" aria-label="Danh mục">
      <a class="dock-btn" routerLink="/" title="Tất cả danh mục"><app-icon name="grid" /></a>
      @for (c of shortcuts(); track c.name) {
        <a
          class="dock-btn"
          [class.active]="c.name === active()"
          [routerLink]="['/category', c.name]"
          [title]="c.name + ' (' + c.count + ')'"
        >
          <span class="badge sm" [style.background]="c.badge.color">{{ c.badge.text }}</span>
        </a>
      }
    </nav>
  `,
})
export class CategoryDock {
  readonly active = input<string>();
  private readonly store = inject(RepoStore);

  protected readonly shortcuts = computed(() =>
    this.store
      .categories()
      .slice(0, MAX_SHORTCUTS)
      .map((c) => ({ name: c.name, count: c.repos.length, badge: langBadge(c.name) })),
  );
}
`````

### `src/app/shared/flow-canvas.ts`

`````ts
import { Component, computed, effect, input, output, signal, untracked } from '@angular/core';
import { Badge, Tone } from '../core/visual';
import { Icon, IconName } from './icon';

export interface FlowNode {
  id: string;
  title: string;
  subtitle: string;
  tone: Tone;
  badge?: Badge;
  icon?: IconName;
}

interface FlowItem {
  node: FlowNode;
  x: number;
  y: number;
  edge: string;
  root: boolean;
}

type Point = [number, number];

const NODE = 104;
const GAP_X = 48;
const GAP_Y = 72;
const PAD = 40;
const TRUNK = 36;
const MAX_COLS = 5;
const MIN_ZOOM = 0.4;
const MAX_ZOOM = 1.6;

/** Orthogonal polyline with rounded corners, as an SVG path. */
function roundedPath(points: Point[], radius: number): string {
  const pts = points.filter(
    (p, i) => i === 0 || p[0] !== points[i - 1][0] || p[1] !== points[i - 1][1],
  );
  let d = `M${pts[0][0]} ${pts[0][1]}`;
  for (let i = 1; i < pts.length - 1; i++) {
    const [px, py] = pts[i - 1];
    const [x, y] = pts[i];
    const [nx, ny] = pts[i + 1];
    const r = Math.min(radius, Math.hypot(x - px, y - py) / 2, Math.hypot(nx - x, ny - y) / 2);
    const fromX = x - Math.sign(x - px) * r;
    const fromY = y - Math.sign(y - py) * r;
    const toX = x + Math.sign(nx - x) * r;
    const toY = y + Math.sign(ny - y) * r;
    d += ` L${fromX} ${fromY} Q${x} ${y} ${toX} ${toY}`;
  }
  const last = pts[pts.length - 1];
  return `${d} L${last[0]} ${last[1]}`;
}

/** Pannable, zoomable canvas: one root node on top, linked to a grid of child nodes. */
@Component({
  selector: 'app-flow-canvas',
  imports: [Icon],
  template: `
    <div
      class="flow"
      [class.panning]="panning()"
      (pointerdown)="startPan($event)"
      (pointermove)="movePan($event)"
      (pointerup)="panning.set(false)"
      (pointercancel)="panning.set(false)"
      (wheel)="onWheel($event)"
    >
      <div
        class="flow-stage"
        [style.width.px]="layout().width"
        [style.height.px]="layout().height"
        [style.transform]="transform()"
      >
        <svg
          class="flow-edges"
          [attr.width]="layout().width"
          [attr.height]="layout().height"
          aria-hidden="true"
        >
          @for (item of layout().items; track item.node.id) {
            @if (item.edge) {
              <path [attr.d]="item.edge" />
            }
          }
          @if (activeEdge(); as d) {
            <path class="active" [attr.d]="d" />
          }
        </svg>

        @for (item of layout().items; track item.node.id) {
          <button
            type="button"
            class="node"
            [class]="'tone-' + item.node.tone"
            [style.left.px]="item.x"
            [style.top.px]="item.y"
            [title]="item.node.title"
            (pointerenter)="hovered.set(item.node.id)"
            (pointerleave)="hovered.set(null)"
            (click)="item.root ? rootOpen.emit() : nodeOpen.emit(item.node)"
          >
            @if (item.node.badge; as badge) {
              <span class="badge" [style.background]="badge.color">{{ badge.text }}</span>
            } @else if (item.node.icon) {
              <app-icon [name]="item.node.icon" />
            }
            <strong>{{ item.node.title }}</strong>
            <small>{{ item.node.subtitle }}</small>
          </button>
        }
      </div>

      <div class="zoom">
        <button type="button" aria-label="Thu nhỏ" (click)="zoomBy(-0.15)">
          <app-icon name="minus" />
        </button>
        <button type="button" aria-label="Phóng to" (click)="zoomBy(0.15)">
          <app-icon name="plus" />
        </button>
      </div>
    </div>
  `,
})
export class FlowCanvas {
  readonly root = input.required<FlowNode>();
  readonly nodes = input.required<FlowNode[]>();
  readonly nodeOpen = output<FlowNode>();
  readonly rootOpen = output<void>();

  protected readonly hovered = signal<string | null>(null);
  protected readonly panning = signal(false);
  private readonly zoom = signal(1);
  private readonly offset = signal({ x: 0, y: 0 });
  private grab = { x: 0, y: 0 };

  protected readonly transform = computed(() => {
    const { x, y } = this.offset();
    return `translate(calc(-50% + ${x}px), ${y}px) scale(${this.zoom()})`;
  });

  protected readonly layout = computed(() => {
    const nodes = this.nodes();
    const cols = Math.max(1, Math.min(MAX_COLS, Math.ceil(Math.sqrt(nodes.length * 1.5))));
    const rows = Math.ceil(nodes.length / cols);
    const gridX = PAD + TRUNK;
    const gridWidth = cols * NODE + (cols - 1) * GAP_X;
    const rowY = (row: number) => PAD + (row + 1) * (NODE + GAP_Y);
    // Each row hangs from a horizontal "bus" line that sits in the gap above it.
    const busY = (row: number) => rowY(row) - GAP_Y / 2;
    const rootX = gridX + (gridWidth - NODE) / 2;
    const rootCx = rootX + NODE / 2;

    const items: FlowItem[] = [{ node: this.root(), x: rootX, y: PAD, edge: '', root: true }];
    nodes.forEach((node, i) => {
      const row = Math.floor(i / cols);
      const x = gridX + (i % cols) * (NODE + GAP_X);
      const cx = x + NODE / 2;
      // Rows below the first are reached through a vertical trunk left of the grid,
      // so no edge ever crosses a node.
      const trunk: Point[] = row === 0 ? [] : [[PAD, busY(0)], [PAD, busY(row)]];
      const points: Point[] = [
        [rootCx, PAD + NODE],
        [rootCx, busY(0)],
        ...trunk,
        [cx, busY(row)],
        [cx, rowY(row)],
      ];
      items.push({ node, x, y: rowY(row), edge: roundedPath(points, 14), root: false });
    });

    return { items, width: gridX + gridWidth + PAD, height: rowY(rows - 1) + NODE + PAD + 64 };
  });

  protected readonly activeEdge = computed(
    () => this.layout().items.find((item) => item.node.id === this.hovered())?.edge ?? '',
  );

  constructor() {
    // A new root means a new graph: go back to the top and drop the stale hover.
    effect(() => {
      this.root().id;
      untracked(() => {
        this.offset.set({ x: 0, y: 0 });
        this.hovered.set(null);
      });
    });
  }

  protected startPan(event: PointerEvent): void {
    if ((event.target as Element).closest('.node, .zoom')) return;
    const { x, y } = this.offset();
    this.grab = { x: event.clientX - x, y: event.clientY - y };
    this.panning.set(true);
    (event.currentTarget as Element).setPointerCapture(event.pointerId);
  }

  protected movePan(event: PointerEvent): void {
    if (!this.panning()) return;
    this.offset.set({ x: event.clientX - this.grab.x, y: event.clientY - this.grab.y });
  }

  /** Wheel scrolls the canvas; Ctrl + wheel zooms. */
  protected onWheel(event: WheelEvent): void {
    event.preventDefault();
    if (event.ctrlKey) {
      this.zoomBy(event.deltaY < 0 ? 0.1 : -0.1);
    } else {
      this.offset.update((o) => ({ x: o.x - event.deltaX, y: o.y - event.deltaY }));
    }
  }

  protected zoomBy(delta: number): void {
    this.zoom.update((z) => Math.min(MAX_ZOOM, Math.max(MIN_ZOOM, +(z + delta).toFixed(2))));
  }
}
`````

### `src/app/shared/icon.ts`

`````ts
import { Component, computed, input } from '@angular/core';

const ICONS = {
  home: ['M3 10.5 12 3l9 7.5V20a1 1 0 0 1-1 1h-5v-6H9v6H4a1 1 0 0 1-1-1z'],
  grid: ['M4 4h7v7H4z', 'M13 4h7v7h-7z', 'M4 13h7v7H4z', 'M13 13h7v7h-7z'],
  search: ['M11 4a7 7 0 1 0 0 14 7 7 0 0 0 0-14z', 'M20 20l-3.5-3.5'],
  plus: ['M12 5v14', 'M5 12h14'],
  minus: ['M5 12h14'],
  x: ['M6 6l12 12', 'M18 6L6 18'],
  'chevron-right': ['M9 6l6 6-6 6'],
  'chevron-left': ['M15 6l-6 6 6 6'],
  'arrow-up': ['M12 19V5', 'M6 11l6-6 6 6'],
  folder: ['M3 7a2 2 0 0 1 2-2h4l2 2h8a2 2 0 0 1 2 2v8a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2z'],
  file: ['M14 3H7a2 2 0 0 0-2 2v14a2 2 0 0 0 2 2h10a2 2 0 0 0 2-2V8z', 'M14 3v5h5'],
  external: [
    'M14 4h6v6',
    'M20 4l-9 9',
    'M18 14v4a2 2 0 0 1-2 2H6a2 2 0 0 1-2-2V8a2 2 0 0 1 2-2h4',
  ],
  fork: [
    'M6 3a2 2 0 1 0 0 4 2 2 0 0 0 0-4z',
    'M18 3a2 2 0 1 0 0 4 2 2 0 0 0 0-4z',
    'M12 17a2 2 0 1 0 0 4 2 2 0 0 0 0-4z',
    'M6 7v2a3 3 0 0 0 3 3h6a3 3 0 0 0 3-3V7',
    'M12 12v5',
  ],
} as const;

export type IconName = keyof typeof ICONS;

@Component({
  selector: 'app-icon',
  host: { class: 'icon' },
  template: `
    <svg
      viewBox="0 0 24 24"
      fill="none"
      stroke="currentColor"
      stroke-width="1.8"
      stroke-linecap="round"
      stroke-linejoin="round"
      aria-hidden="true"
    >
      @for (d of paths(); track d) {
        <path [attr.d]="d" />
      }
    </svg>
  `,
})
export class Icon {
  readonly name = input.required<IconName>();
  protected readonly paths = computed(() => ICONS[this.name()]);
}
`````

### `src/index.html`

`````html
<!doctype html>
<html lang="vi">
<head>
  <meta charset="utf-8">
  <title>Repo Dashboard</title>
  <base href="/">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <link rel="icon" type="image/x-icon" href="favicon.ico">
</head>
<body>
  <app-root></app-root>
</body>
</html>
`````

### `src/main.ts`

`````ts
import { bootstrapApplication } from '@angular/platform-browser';
import { appConfig } from './app/app.config';
import { App } from './app/app';

bootstrapApplication(App, appConfig)
  .catch((err) => console.error(err));
`````

### `src/styles.scss`

`````scss
:root {
  --ink: #17181a;
  --muted: #8a918d;
  --line: #e6e9e7;
  --panel: #e9eeea;
  --page: #c8d6cb;
  --shadow: 0 6px 20px -8px rgba(0, 0, 0, 0.28);
  font-family: 'Segoe UI', system-ui, -apple-system, Roboto, sans-serif;
  font-size: 14px;
  color: var(--ink);
}

* {
  box-sizing: border-box;
}

html,
body {
  height: 100%;
  margin: 0;
}

body {
  padding: 20px;
  background: var(--page);
}

a {
  color: inherit;
  text-decoration: none;
}

button {
  padding: 0;
  border: 0;
  background: none;
  font: inherit;
  color: inherit;
  cursor: pointer;
}

:focus-visible {
  outline: 2px solid #4f7cff;
  outline-offset: 2px;
}

.icon {
  display: inline-flex;
  flex: none;
  width: 20px;
  height: 20px;

  svg {
    width: 100%;
    height: 100%;
  }
}

/* App frame and dark rail */
.frame {
  display: flex;
  height: calc(100vh - 40px);
  overflow: hidden;
  border-radius: 28px;
  background: #fff;
  box-shadow: 0 30px 60px -30px rgba(40, 60, 45, 0.45);
}

.rail {
  display: flex;
  flex: none;
  flex-direction: column;
  align-items: center;
  gap: 10px;
  width: 64px;
  padding: 18px 0;
  background: var(--ink);
  color: #fff;

  .logo {
    margin-bottom: 14px;
  }

  .spacer {
    flex: 1;
  }
}

.rail-btn {
  display: grid;
  place-items: center;
  width: 40px;
  height: 40px;
  border-radius: 50%;
  color: #c9ccca;

  &:hover,
  &.active {
    background: #3a3c3f;
    color: #fff;
  }
}

.avatar {
  width: 34px;
  height: 34px;
  border-radius: 50%;
  object-fit: cover;
  background: #3a3c3f;
}

.content,
.page {
  display: flex;
  flex: 1;
  min-width: 0;
  min-height: 0;
}

.state {
  max-width: 420px;
  margin: auto;
  color: var(--muted);
  text-align: center;

  strong {
    color: var(--ink);
  }

  code {
    padding: 1px 6px;
    border-radius: 6px;
    background: var(--panel);
    color: var(--ink);
  }
}

/* Shared pieces */
.tone-pink { background: #fbe4e8; }
.tone-blue { background: #e3f0fb; }
.tone-green { background: #e4f1e2; }
.tone-violet { background: #ebe6fa; }
.tone-gray { background: #f1f2f1; }
.tone-dark { background: var(--ink); color: #fff; }

.badge {
  display: grid;
  flex: none;
  place-items: center;
  width: 36px;
  height: 36px;
  border-radius: 50%;
  color: #fff;
  font-size: 12px;
  font-weight: 700;

  &.sm {
    width: 28px;
    height: 28px;
    font-size: 10px;
  }
}

.pill {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  height: 40px;
  padding: 0 16px 0 12px;
  border-radius: 999px;
  background: #fff;
  box-shadow: var(--shadow);
  font-size: 13px;
  font-weight: 600;
}

.count {
  margin-left: auto;
  color: var(--muted);
  font-size: 12px;
  font-weight: 400;
}

.search {
  display: flex;
  flex: none;
  align-items: center;
  gap: 10px;
  height: 44px;
  padding: 0 16px;
  border: 1px solid var(--line);
  border-radius: 999px;
  background: #f6f7f6;

  &:focus-within {
    border-color: #9aa39e;
  }

  input {
    flex: 1;
    min-width: 0;
    border: 0;
    outline: 0;
    background: none;
    font: inherit;
  }
}

.dotted {
  background-image: radial-gradient(#d9dedb 1px, transparent 1px);
  background-size: 22px 22px;
}

/* Home: category grid */
.home {
  @extend .dotted;
  flex: 1;
  overflow: auto;
  padding: 36px 44px;
}

.home-head {
  display: flex;
  align-items: flex-end;
  justify-content: space-between;
  gap: 24px;
  margin-bottom: 28px;

  h1 {
    margin: 0 0 6px;
    font-size: 28px;
  }

  p {
    margin: 0;
    color: var(--muted);
  }

  .search {
    width: 320px;
    background: #fff;
  }
}

.cat-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(190px, 1fr));
  gap: 20px;
}

.cat-card {
  display: flex;
  flex-direction: column;
  gap: 6px;
  min-height: 170px;
  padding: 20px;
  border-radius: 28px;
  transition: transform 0.15s, box-shadow 0.15s;

  &:hover {
    transform: translateY(-3px);
    box-shadow: var(--shadow);
  }

  strong {
    margin-top: 10px;
    font-size: 16px;
  }

  .cat-count {
    font-size: 13px;
  }

  small {
    display: -webkit-box;
    margin-top: auto;
    overflow: hidden;
    color: var(--muted);
    -webkit-line-clamp: 2;
    -webkit-box-orient: vertical;
  }
}

.section-title {
  display: flex;
  align-items: baseline;
  gap: 10px;
  margin: 36px 0 16px;
  font-size: 20px;

  .count {
    margin-left: 0;
    font-size: 14px;
  }
}

/* Repository cards: at most 4 per row, fewer on narrow screens. */
.repo-grid {
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  gap: 20px;

  @media (max-width: 1200px) {
    grid-template-columns: repeat(3, minmax(0, 1fr));
  }

  @media (max-width: 900px) {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }

  .cat-card {
    min-height: 150px;

    strong {
      overflow: hidden;
      text-overflow: ellipsis;
      white-space: nowrap;
    }

    small {
      margin-top: 0;
      font-size: 12px;
      line-height: 1.45;
      -webkit-line-clamp: 3;
    }
  }
}

/* Workspace: canvas */
.work {
  @extend .dotted;
  position: relative;
  display: grid;
  flex: 1;
  place-items: center;
  min-width: 0;
  overflow: hidden;
}

.dock {
  position: absolute;
  top: 16px;
  left: 14px;
  z-index: 2;
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.dock-btn {
  display: grid;
  place-items: center;
  width: 42px;
  height: 42px;
  border-radius: 50%;
  background: #fff;
  box-shadow: var(--shadow);

  &.active {
    outline: 2px solid var(--ink);
  }
}

.flow {
  position: absolute;
  inset: 0;
  overflow: hidden;
  cursor: grab;
  touch-action: none;

  &.panning {
    cursor: grabbing;
  }
}

.flow-stage {
  position: absolute;
  top: 0;
  left: 50%;
  transform-origin: top center;
}

.flow-edges {
  position: absolute;
  inset: 0;
  pointer-events: none;

  path {
    fill: none;
    stroke: #c3cac6;
    stroke-width: 1.5;

    &.active {
      stroke: var(--ink);
      stroke-width: 2;
    }
  }
}

.node {
  position: absolute;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 3px;
  width: 104px;
  height: 104px;
  padding: 8px;
  border-radius: 26px;
  text-align: center;
  transition: transform 0.15s, box-shadow 0.15s;

  &:hover {
    transform: translateY(-2px);
    box-shadow: var(--shadow);
  }

  .icon {
    width: 28px;
    height: 28px;
    margin-bottom: 4px;
  }

  .badge {
    margin-bottom: 4px;
  }

  strong,
  small {
    max-width: 100%;
    overflow: hidden;
    text-overflow: ellipsis;
    white-space: nowrap;
  }

  strong {
    font-size: 12px;
    font-weight: 600;
  }

  small {
    color: var(--muted);
    font-size: 10px;
  }

  &.tone-dark small {
    color: #a9adab;
  }
}

.zoom {
  position: absolute;
  right: 16px;
  bottom: 16px;
  display: flex;
  gap: 10px;

  button {
    display: grid;
    place-items: center;
    width: 40px;
    height: 40px;
    border-radius: 50%;
    background: #fff;
    box-shadow: var(--shadow);
  }
}

.bar {
  position: absolute;
  bottom: 16px;
  z-index: 2;
}

.bar-left {
  left: 16px;
}

.bar-center {
  left: 50%;
  max-width: calc(100% - 420px);
  transform: translateX(-50%);
}

.crumbs {
  gap: 6px;
  padding: 0 16px;
  overflow: hidden;
  font-weight: 400;
  white-space: nowrap;

  button {
    color: var(--muted);

    &:hover,
    &.current {
      color: var(--ink);
    }

    &.current {
      font-weight: 600;
    }
  }

  span {
    color: var(--muted);
  }

  .count {
    margin-left: 8px;
  }
}

/* Workspace: side panel */
.side {
  display: flex;
  flex: none;
  flex-direction: column;
  gap: 12px;
  width: 320px;
  padding: 12px;
}

.panel {
  flex: 1;
  min-height: 0;
  overflow-y: auto;
  padding: 12px 10px;
  border-radius: 24px;
  background: var(--panel);

  summary {
    display: flex;
    align-items: center;
    gap: 8px;
    padding: 10px 8px;
    font-weight: 600;
    list-style: none;
    cursor: pointer;

    &::-webkit-details-marker {
      display: none;
    }

    .icon {
      width: 14px;
      height: 14px;
      transition: transform 0.15s;
    }
  }

  details[open] > summary .icon {
    transform: rotate(90deg);
  }
}

.item {
  display: flex;
  align-items: flex-start;
  gap: 10px;
  width: 100%;
  padding: 8px;
  border-radius: 14px;
  text-align: left;

  &:hover {
    background: rgba(255, 255, 255, 0.65);
  }
}

.item-icon {
  display: grid;
  flex: none;
  place-items: center;
  width: 34px;
  height: 34px;
  border-radius: 50%;
  background: #fff;

  .icon {
    width: 16px;
    height: 16px;
  }
}

.item-text {
  min-width: 0;

  strong {
    display: block;
    overflow: hidden;
    font-size: 13px;
    text-overflow: ellipsis;
    white-space: nowrap;
  }

  small {
    display: -webkit-box;
    overflow: hidden;
    color: var(--muted);
    font-size: 11px;
    -webkit-line-clamp: 2;
    -webkit-box-orient: vertical;
  }
}

.about {
  padding: 0 8px 8px;
  font-size: 13px;

  p {
    margin: 0 0 8px;
  }

  small {
    color: var(--muted);
  }
}

.chips {
  display: flex;
  flex-wrap: wrap;
  gap: 6px;

  span {
    padding: 2px 10px;
    border-radius: 999px;
    background: #fff;
    font-size: 12px;
  }
}

.side-foot {
  flex: none;
  justify-content: center;
  border: 1px solid var(--line);
  box-shadow: none;
}

/* File viewer */
.viewer {
  position: absolute;
  inset: 16px 16px 72px 70px;
  z-index: 3;
  display: flex;
  flex-direction: column;
  overflow: hidden;
  border: 1px solid var(--line);
  border-radius: 22px;
  background: #fff;
  box-shadow: 0 20px 50px -20px rgba(0, 0, 0, 0.35);

  header {
    display: flex;
    flex: none;
    align-items: center;
    gap: 10px;
    padding: 10px 12px 10px 16px;
    border-bottom: 1px solid var(--line);

    strong {
      overflow: hidden;
      text-overflow: ellipsis;
      white-space: nowrap;
    }

    small {
      flex: none;
      color: var(--muted);
    }
  }
}

.icon-btn {
  display: grid;
  flex: none;
  place-items: center;
  width: 32px;
  height: 32px;
  margin-left: auto;
  border-radius: 50%;

  &:hover {
    background: var(--panel);
  }
}

.code {
  display: flex;
  flex: 1;
  align-items: flex-start;
  overflow: auto;
  font: 12.5px/1.6 Consolas, 'Cascadia Code', monospace;

  pre {
    margin: 0;
    padding: 14px 16px;
    font: inherit;
    tab-size: 4;
  }

  .gutter {
    position: sticky;
    left: 0;
    flex: none;
    border-right: 1px solid var(--line);
    background: #fafbfa;
    color: #b0b6b2;
    text-align: right;
    user-select: none;
  }
}

.viewer-msg {
  display: grid;
  flex: 1;
  place-items: center;
  margin: 0;
  padding: 24px;
  overflow: auto;
  color: var(--muted);

  img {
    max-width: 100%;
    max-height: 100%;
  }
}
`````

### `tools/dev.mjs`

`````js
// Starts the local API and the Angular dev server together.
import './server.mjs';
import { spawn } from 'node:child_process';
import path from 'node:path';
import { fileURLToPath } from 'node:url';

const ROOT = path.resolve(path.dirname(fileURLToPath(import.meta.url)), '..');
const ngCli = path.join(ROOT, 'node_modules', '@angular', 'cli', 'bin', 'ng.js');

const ng = spawn(process.execPath, [ngCli, 'serve', ...process.argv.slice(2)], {
  cwd: ROOT,
  stdio: 'inherit',
});
ng.on('exit', (code) => process.exit(code ?? 0));
`````

### `tools/make-rebuild-doc.mjs`

`````js
// Builds REBUILD.md: one document with every source file of this project and the steps to
// restore it on another machine. The prose comes from tools/rebuild-guide.md.
// Usage: node tools/make-rebuild-doc.mjs
import { readFile, readdir, writeFile } from 'node:fs/promises';
import path from 'node:path';
import { fileURLToPath } from 'node:url';

const ROOT = path.resolve(path.dirname(fileURLToPath(import.meta.url)), '..');
const OUTPUT = 'REBUILD.md';
// Top-level entries that are generated or downloaded, so they are not part of the document.
const SKIP = new Set(['node_modules', 'dist', '.angular', 'repos', 'data', '.git', 'yarn.lock', OUTPUT]);
// Five backticks: longer than any fence used inside the source files.
const FENCE = '`'.repeat(5);
const LANGUAGES = { '.ts': 'ts', '.mjs': 'js', '.json': 'json', '.html': 'html', '.scss': 'scss', '.md': 'md' };

async function listFiles(dir = '') {
  const files = [];
  for (const entry of await readdir(path.join(ROOT, dir), { withFileTypes: true })) {
    const rel = dir ? `${dir}/${entry.name}` : entry.name;
    if (SKIP.has(rel)) continue;
    if (entry.isDirectory()) files.push(...(await listFiles(rel)));
    else if (entry.isFile()) files.push(rel);
  }
  return files.sort();
}

async function fileBlock(rel) {
  const buffer = await readFile(path.join(ROOT, rel));
  const binary = buffer.subarray(0, 8000).includes(0);
  const body = binary
    ? buffer.toString('base64').replace(/.{1,100}/g, '$&\n')
    : buffer.toString('utf8').replace(/\r\n/g, '\n');
  if (body.includes(FENCE)) throw new Error(`${rel} contains the block delimiter`);
  const info = binary ? 'base64' : (LANGUAGES[path.extname(rel)] ?? 'text');
  const newline = body === '' || body.endsWith('\n') ? '' : '\n';
  return `### \`${rel}\`\n\n${FENCE}${info}\n${body}${newline}${FENCE}\n`;
}

const files = await listFiles();
const blocks = await Promise.all(files.map(fileBlock));
const restoreScript = (await readFile(path.join(ROOT, 'tools/restore.mjs'), 'utf8')).replace(/\r\n/g, '\n');
const guide = (await readFile(path.join(ROOT, 'tools/rebuild-guide.md'), 'utf8'))
  .replace(/\r\n/g, '\n')
  .replace('{{RESTORE_SCRIPT}}', () => '```js\n' + restoreScript + '```')
  .replace('{{FILE_COUNT}}', String(files.length));

await writeFile(path.join(ROOT, OUTPUT), `${guide.trimEnd()}\n\n${blocks.join('\n')}`);
console.log(`Wrote ${OUTPUT} with ${files.length} files.`);
`````

### `tools/rebuild-guide.md`

`````md
# Repo Dashboard: tài liệu dựng lại dự án

Tài liệu này chứa toàn bộ {{FILE_COUNT}} file nguồn của dự án `repo-dashboard`, đúng nội dung như trên máy gốc. Làm theo các bước bên dưới là dựng lại được dự án giống hệt.

## Dự án làm gì

Dashboard Angular hiển thị toàn bộ repository của tài khoản GitHub `Sylphvo`:

- **Trang chủ**: lưới danh mục theo ngôn ngữ chính (Python, TypeScript...), bên dưới là thẻ từng repository (tên và mô tả, tối đa 4 thẻ mỗi hàng).
- **Trang danh mục**: canvas dạng sơ đồ với node danh mục nối tới các node repository, bảng bên phải có ô tìm kiếm.
- **Trang repository**: cùng bố cục, node là thư mục và tệp; bấm thư mục để đi sâu vào, bấm tệp để xem nội dung.

Các phần chính:

- `tools/sync-repos.mjs`: clone nông (`--depth 1`) mọi repository vào `repos/` và ghi `data/repos.json`. Chạy lại được nhiều lần: repo đã xong được giữ, repo dở được clone lại, mỗi repo thử tối đa 3 lần.
- `tools/server.mjs`: API cục bộ chỉ đọc ở cổng 4310 (danh sách repo, cây thư mục, nội dung tệp), chặn đường dẫn ra ngoài repo và thư mục `.git`.
- `tools/dev.mjs`: chạy API và `ng serve` cùng lúc; `proxy.conf.json` chuyển `/api` từ cổng 4200 sang 4310.

## Có đầy đủ không

Có. Mọi file nguồn và cấu hình đều nằm trong tài liệu này, kể cả `favicon.ico` (dạng base64). Những thứ không nằm trong tài liệu đều được tạo lại tự động:

| Không có trong tài liệu | Tạo lại bằng |
| --- | --- |
| `node_modules/` | `yarn install` |
| `yarn.lock` | `yarn install` tạo mới. Phiên bản thư viện có thể nhỉnh hơn một chút nhưng vẫn trong Angular 22.x theo `package.json`. |
| `repos/` (106 repo đã clone) | `yarn sync` tải lại từ GitHub |
| `data/repos.json` | `yarn sync` |

## Yêu cầu trên máy mới

- Node.js 22.15 trở lên (script sync dùng cờ `--use-system-ca`).
- Git.
- Yarn 1: chạy `corepack enable` một lần. Có thể dùng npm thay yarn, khi đó gõ `npm install` và `npm run <tên lệnh>`.
- Khoảng 20 GB trống cho các repo được clone.

## Các bước dựng lại

1. Chép file `REBUILD.md` này sang máy mới, đặt vào một thư mục trống.

2. Trong cùng thư mục, tạo file `restore.mjs` với nội dung sau:

{{RESTORE_SCRIPT}}

3. Tách các file ra thư mục `repo-dashboard`:

   ```
   node restore.mjs REBUILD.md repo-dashboard
   ```

   Lệnh in ra `Restored {{FILE_COUNT}} files`.

4. Cài thư viện và kiểm tra:

   ```
   cd repo-dashboard
   yarn install
   yarn build
   yarn test --watch=false
   ```

5. Clone toàn bộ repository (mất từ vài phút đến vài giờ tuỳ mạng):

   ```
   yarn sync
   ```

   Muốn lấy cả repo private thì đặt biến môi trường `GITHUB_TOKEN` (Personal Access Token có quyền đọc repo) trước khi chạy. Nếu có repo lỗi, chạy lại `yarn sync`.

6. Chạy dashboard:

   ```
   yarn dev
   ```

   Mở http://localhost:4200.

## Đưa lên GitHub

Tạo một repo trống tại https://github.com/new (không tick README hay .gitignore), rồi trong thư mục `repo-dashboard`:

```
git init
git add .
git commit -m "Repo dashboard"
git branch -M main
git remote add origin https://github.com/Sylphvo/<tên-repo>.git
git push -u origin main
```

`repos/` và `data/` đã có trong `.gitignore` nên không bị đẩy lên.

## Tuỳ chọn: cấu hình VS Code / Kiro

Nếu mở thư mục cha của `repo-dashboard` trong IDE, tạo `.vscode/settings.json` ở thư mục cha với nội dung dưới đây. Nó giúp IDE không quét, tự fetch và tìm kiếm trong hơn 100 repo đã clone (trên máy gốc, IDE tự fetch các repo này và làm chậm việc clone).

```json
{
  "git.repositoryScanIgnoredFolders": ["node_modules", "repos"],
  "files.watcherExclude": { "**/repo-dashboard/repos/**": true },
  "search.exclude": { "**/repo-dashboard/repos": true }
}
```

## Cập nhật tài liệu này

Sau khi sửa code, chạy `node tools/make-rebuild-doc.mjs` để tạo lại `REBUILD.md` từ các file hiện tại.

## Toàn bộ file nguồn

Mỗi mục bên dưới là một file: tiêu đề là đường dẫn, khối code là nội dung. Không sửa tay các khối này, vì `restore.mjs` đọc chúng.
`````

### `tools/restore.mjs`

`````js
// Recreates the project files from REBUILD.md.
// Usage: node restore.mjs REBUILD.md repo-dashboard
import { mkdirSync, readFileSync, writeFileSync } from 'node:fs';
import path from 'node:path';

const [docPath, targetDir] = process.argv.slice(2);
if (!docPath || !targetDir) {
  console.error('Usage: node restore.mjs REBUILD.md <target-folder>');
  process.exit(1);
}

// \x60 is the backtick character. It is written this way so that this script can itself
// be stored inside the document without clashing with the block delimiter.
const FENCE = '\x60'.repeat(5);
const HEADING = /^### \x60([^\x60]+)\x60$/;

const lines = readFileSync(docPath, 'utf8').split(/\r?\n/);
const root = path.resolve(targetDir);
let count = 0;

for (let i = 0; i < lines.length; i++) {
  const heading = HEADING.exec(lines[i]);
  if (!heading) continue;
  const file = heading[1];

  const start = lines.findIndex((line, n) => n > i && line.startsWith(FENCE));
  const end = start < 0 ? -1 : lines.findIndex((line, n) => n > start && line === FENCE);
  if (end < 0) throw new Error('Unclosed block for ' + file);

  // Never write outside the target folder.
  const target = path.resolve(root, file);
  if (!target.startsWith(root + path.sep)) throw new Error('Unsafe path: ' + file);

  const body = lines.slice(start + 1, end);
  const isBinary = lines[start] === FENCE + 'base64';
  const data = isBinary
    ? Buffer.from(body.join(''), 'base64')
    : body.length
      ? body.join('\n') + '\n'
      : '';

  mkdirSync(path.dirname(target), { recursive: true });
  writeFileSync(target, data);
  count++;
  i = end;
}

console.log('Restored ' + count + ' files into ' + root);
`````

### `tools/server.mjs`

`````js
// Read-only local API for the dashboard: repository manifest, directory listings and file contents.
import { createServer } from 'node:http';
import { readFile, readdir, realpath, stat } from 'node:fs/promises';
import path from 'node:path';
import { fileURLToPath } from 'node:url';

const ROOT = path.resolve(path.dirname(fileURLToPath(import.meta.url)), '..');
const REPOS_DIR = path.join(ROOT, 'repos');
const MANIFEST = path.join(ROOT, 'data', 'repos.json');
const PORT = Number(process.env.API_PORT) || 4310;
const MAX_TEXT_BYTES = 512 * 1024;
const MAX_IMAGE_BYTES = 10 * 1024 * 1024;
const SAFE_NAME = /^(?!\.{1,2}$)[\w.-]+$/;
const ALLOWED_HOSTS = new Set(['localhost', '127.0.0.1', '[::1]']);
const IMAGE_TYPES = {
  '.png': 'image/png',
  '.jpg': 'image/jpeg',
  '.jpeg': 'image/jpeg',
  '.gif': 'image/gif',
  '.webp': 'image/webp',
  '.ico': 'image/x-icon',
  '.svg': 'image/svg+xml',
};

class HttpError extends Error {
  constructor(status, message) {
    super(message);
    this.status = status;
  }
}

/** Maps (repo, relative path) to a real path that is guaranteed to stay inside that repository. */
async function resolveInRepo(repo, relPath) {
  if (!SAFE_NAME.test(repo ?? '')) throw new HttpError(400, 'Invalid repository name');
  const root = path.join(REPOS_DIR, repo);
  const target = path.resolve(root, relPath ?? '');
  const rel = path.relative(root, target);
  const escapes = rel === '..' || rel.startsWith('..' + path.sep) || path.isAbsolute(rel);
  if (escapes || rel.split(path.sep).some((part) => part.toLowerCase() === '.git')) {
    throw new HttpError(400, 'Invalid path');
  }
  // Resolve symlinks so a link committed in a repository cannot point outside of it.
  let realRoot, realTarget;
  try {
    [realRoot, realTarget] = await Promise.all([realpath(root), realpath(target)]);
  } catch {
    throw new HttpError(404, 'Not found');
  }
  if (realTarget !== realRoot && !realTarget.startsWith(realRoot + path.sep)) {
    throw new HttpError(400, 'Invalid path');
  }
  return realTarget;
}

async function listTree(query) {
  const dir = await resolveInRepo(query.get('repo'), query.get('path'));
  if (!(await stat(dir)).isDirectory()) throw new HttpError(400, 'Not a directory');
  const dirents = await readdir(dir, { withFileTypes: true });
  const entries = await Promise.all(
    dirents
      .filter((d) => d.name.toLowerCase() !== '.git' && (d.isDirectory() || d.isFile()))
      .map(async (d) => ({
        name: d.name,
        type: d.isDirectory() ? 'dir' : 'file',
        size: d.isFile() ? (await stat(path.join(dir, d.name))).size : 0,
      })),
  );
  return entries.sort((a, b) =>
    a.type === b.type ? a.name.localeCompare(b.name) : a.type === 'dir' ? -1 : 1,
  );
}

async function readFileView(query) {
  const target = await resolveInRepo(query.get('repo'), query.get('path'));
  const info = await stat(target);
  if (!info.isFile()) throw new HttpError(400, 'Not a file');
  const view = { path: query.get('path'), size: info.size };
  if (path.extname(target).toLowerCase() in IMAGE_TYPES) return { ...view, kind: 'image' };
  if (info.size > MAX_TEXT_BYTES) return { ...view, kind: 'large' };
  const buffer = await readFile(target);
  if (buffer.subarray(0, 8000).includes(0)) return { ...view, kind: 'binary' };
  return { ...view, kind: 'text', content: buffer.toString('utf8') };
}

async function sendImage(query, res) {
  const target = await resolveInRepo(query.get('repo'), query.get('path'));
  const type = IMAGE_TYPES[path.extname(target).toLowerCase()];
  if (!type) throw new HttpError(415, 'Not an image');
  const info = await stat(target);
  if (!info.isFile() || info.size > MAX_IMAGE_BYTES) throw new HttpError(413, 'Image too large');
  res.writeHead(200, {
    'Content-Type': type,
    'X-Content-Type-Options': 'nosniff',
    // Repository files are untrusted: an SVG opened directly must not run scripts.
    'Content-Security-Policy': "default-src 'none'; style-src 'unsafe-inline'; sandbox",
  });
  res.end(await readFile(target));
}

function sendJson(res, status, body) {
  res.writeHead(status, { 'Content-Type': 'application/json; charset=utf-8' });
  res.end(typeof body === 'string' ? body : JSON.stringify(body));
}

const server = createServer(async (req, res) => {
  try {
    // Only answer requests addressed to this machine (blocks DNS rebinding from other sites).
    const host = (req.headers.host ?? '').replace(/:\d+$/, '');
    if (!ALLOWED_HOSTS.has(host)) throw new HttpError(403, 'Forbidden');
    if (req.method !== 'GET') throw new HttpError(405, 'Method not allowed');

    const url = new URL(req.url, 'http://localhost');
    switch (url.pathname) {
      case '/api/repos':
        return sendJson(res, 200, await readFile(MANIFEST, 'utf8'));
      case '/api/tree':
        return sendJson(res, 200, await listTree(url.searchParams));
      case '/api/file':
        return sendJson(res, 200, await readFileView(url.searchParams));
      case '/api/raw':
        return await sendImage(url.searchParams, res);
      default:
        throw new HttpError(404, 'Not found');
    }
  } catch (err) {
    const status = err.status ?? (err.code === 'ENOENT' ? 404 : 500);
    if (status === 500) console.error(err);
    sendJson(res, status, { error: status === 500 ? 'Internal error' : err.message });
  }
});

server.on('error', (err) => {
  console.error(
    err.code === 'EADDRINUSE' ? `Port ${PORT} is in use. Set API_PORT to another port.` : err,
  );
  process.exit(1);
});

server.listen(PORT, '127.0.0.1', () => {
  console.log(`Repo API listening on http://127.0.0.1:${PORT}`);
});
`````

### `tools/sync-repos.mjs`

`````js
// Shallow-clones every repository of a GitHub account into ./repos and writes ./data/repos.json.
// Usage: node --use-system-ca tools/sync-repos.mjs [github-user]
// Set GITHUB_TOKEN to include private repositories.
// Safe to stop and run again: finished clones are kept, interrupted ones are restarted.
import { execFile } from 'node:child_process';
import { existsSync } from 'node:fs';
import { mkdir, rm, writeFile } from 'node:fs/promises';
import path from 'node:path';
import { fileURLToPath } from 'node:url';
import { promisify } from 'node:util';

const run = promisify(execFile);
const ROOT = path.resolve(path.dirname(fileURLToPath(import.meta.url)), '..');
const REPOS_DIR = path.join(ROOT, 'repos');
const MANIFEST = path.join(ROOT, 'data', 'repos.json');
const USER = process.argv[2] ?? process.env.GITHUB_USER ?? 'Sylphvo';
const TOKEN = process.env.GITHUB_TOKEN;
const CONCURRENCY = 4;
const CLONE_ATTEMPTS = 3;
// Repository names become folder names, so reject anything that is not a plain name.
const SAFE_NAME = /^(?!\.{1,2}$)[\w.-]+$/;

async function github(url) {
  const headers = { 'User-Agent': 'repo-dashboard', Accept: 'application/vnd.github+json' };
  if (TOKEN) headers.Authorization = `Bearer ${TOKEN}`;
  const res = await fetch(url, { headers });
  if (!res.ok) throw new Error(`GitHub API returned ${res.status} for ${url}`);
  return res.json();
}

async function listRepos() {
  const base = TOKEN
    ? 'https://api.github.com/user/repos?affiliation=owner&'
    : `https://api.github.com/users/${encodeURIComponent(USER)}/repos?`;
  const repos = [];
  for (let page = 1; ; page++) {
    const batch = await github(`${base}per_page=100&page=${page}`);
    repos.push(...batch);
    if (batch.length < 100) break;
  }
  return repos.filter(
    (r) => r.owner.login.toLowerCase() === USER.toLowerCase() && SAFE_NAME.test(r.name),
  );
}

function gitEnv() {
  const env = { ...process.env, GIT_TERMINAL_PROMPT: '0', GIT_LFS_SKIP_SMUDGE: '1' };
  if (TOKEN) {
    // Passed through the environment so the token never shows up in the process arguments.
    const basic = Buffer.from(`x-access-token:${TOKEN}`).toString('base64');
    Object.assign(env, {
      GIT_CONFIG_COUNT: '1',
      GIT_CONFIG_KEY_0: 'http.extraHeader',
      GIT_CONFIG_VALUE_0: `Authorization: Basic ${basic}`,
    });
  }
  return env;
}

function git(args) {
  return run('git', args, { env: gitEnv(), maxBuffer: 512 * 1024 * 1024 });
}

/** True when the folder holds a finished clone (an interrupted one has no HEAD commit). */
async function isClone(dir) {
  if (!existsSync(path.join(dir, '.git'))) return false;
  try {
    await git(['-C', dir, 'rev-parse', '--verify', '--quiet', 'HEAD']);
    return true;
  } catch {
    return false;
  }
}

/** Connections drop often on slow or proxied networks, so each clone gets a few attempts. */
async function clone(repo, dir) {
  for (let attempt = 1; ; attempt++) {
    try {
      return await cloneOnce(repo, dir);
    } catch (err) {
      if (attempt === CLONE_ATTEMPTS) throw err;
    }
  }
}

async function cloneOnce(repo, dir) {
  // Anything already at this path is the remains of an interrupted clone.
  await rm(dir, { recursive: true, force: true, maxRetries: 5, retryDelay: 200 });
  await git([
    '-c', 'core.longpaths=true',
    // Give up on a stalled connection (under 1 KB/s for 2 minutes) instead of hanging forever.
    '-c', 'http.lowSpeedLimit=1000',
    '-c', 'http.lowSpeedTime=120',
    'clone', '--depth', '1', '--quiet', repo.clone_url, dir,
  ]);
}

const LANGUAGE_BY_EXT = {
  '.py': 'Python', '.ipynb': 'Jupyter Notebook', '.ts': 'TypeScript', '.tsx': 'TypeScript',
  '.js': 'JavaScript', '.jsx': 'JavaScript', '.mjs': 'JavaScript', '.cjs': 'JavaScript',
  '.html': 'HTML', '.css': 'CSS', '.scss': 'SCSS', '.vue': 'Vue', '.svelte': 'Svelte',
  '.cs': 'C#', '.java': 'Java', '.kt': 'Kotlin', '.go': 'Go', '.rs': 'Rust', '.php': 'PHP',
  '.rb': 'Ruby', '.swift': 'Swift', '.dart': 'Dart', '.lua': 'Lua', '.sql': 'SQL',
  '.c': 'C', '.h': 'C', '.cpp': 'C++', '.cc': 'C++', '.hpp': 'C++',
  '.sh': 'Shell', '.ps1': 'PowerShell',
};
const PROSE_EXT = new Set(['.md', '.mdx']);
const SKIP_DIRS = new Set([
  'node_modules', 'vendor', 'dist', 'build', 'out', 'target', '.next', '__pycache__', 'venv', '.venv',
]);

/**
 * GitHub reports no language for many forks, so derive it from the checked-out files:
 * the language with the most bytes wins, and a docs-only repository counts as Markdown.
 */
async function detectLanguage(dir) {
  let stdout;
  try {
    ({ stdout } = await git(['-C', dir, 'ls-tree', '-r', '-l', '-z', 'HEAD']));
  } catch {
    return null; // empty repository
  }
  const bytes = new Map();
  let prose = 0;
  for (const record of stdout.split('\0')) {
    const tab = record.indexOf('\t');
    if (tab < 0) continue;
    const file = record.slice(tab + 1);
    if (/\.min\.(js|css)$/.test(file) || file.split('/').some((part) => SKIP_DIRS.has(part))) continue;
    const size = Number(record.slice(0, tab).trim().split(/\s+/)[3]) || 0;
    const ext = path.extname(file).toLowerCase();
    if (PROSE_EXT.has(ext)) prose += size;
    const language = LANGUAGE_BY_EXT[ext];
    if (language) bytes.set(language, (bytes.get(language) ?? 0) + size);
  }
  const top = [...bytes].sort((a, b) => b[1] - a[1])[0];
  return top ? top[0] : prose > 0 ? 'Markdown' : null;
}

async function toEntry(repo, dir, cloned) {
  return {
    name: repo.name,
    description: repo.description,
    language: repo.language ?? (cloned ? await detectLanguage(dir) : null),
    topics: repo.topics ?? [],
    fork: repo.fork,
    private: repo.private,
    stars: repo.stargazers_count,
    updatedAt: repo.updated_at,
    htmlUrl: repo.html_url,
    cloned,
  };
}

// Smallest repositories first, so most of the dashboard fills in early on a slow connection.
const repos = (await listRepos()).sort((a, b) => a.size - b.size);
const owner = await github(`https://api.github.com/users/${encodeURIComponent(USER)}`);
await mkdir(REPOS_DIR, { recursive: true });
await mkdir(path.dirname(MANIFEST), { recursive: true });

const entries = new Map();
let saving = Promise.resolve();

/** Rewrites the manifest; called after every repository so the dashboard can follow progress. */
function saveManifest() {
  const manifest = {
    owner: { login: owner.login, avatarUrl: owner.avatar_url, htmlUrl: owner.html_url },
    syncedAt: new Date().toISOString(),
    repos: [...entries.values()].sort((a, b) => b.updatedAt.localeCompare(a.updatedAt)),
  };
  saving = saving.then(() => writeFile(MANIFEST, JSON.stringify(manifest, null, 2)));
  return saving;
}

const pending = [];
for (const repo of repos) {
  const dir = path.join(REPOS_DIR, repo.name);
  const cloned = await isClone(dir);
  entries.set(repo.name, await toEntry(repo, dir, cloned));
  if (!cloned) pending.push(repo);
}
await saveManifest();
console.log(
  `${repos.length} repositories for ${USER}: ${repos.length - pending.length} already cloned, ` +
    `${pending.length} to clone into ${REPOS_DIR}`,
);

const failures = [];
const total = pending.length;
let done = 0;

async function worker() {
  for (let repo = pending.shift(); repo; repo = pending.shift()) {
    const dir = path.join(REPOS_DIR, repo.name);
    let status = 'cloned';
    try {
      await clone(repo, dir);
      entries.set(repo.name, await toEntry(repo, dir, true));
      await saveManifest();
    } catch (err) {
      status = 'FAILED';
      failures.push(`${repo.name}: ${String(err.stderr || err.message).trim().split('\n').pop()}`);
    }
    console.log(`[${++done}/${total}] ${status.padEnd(6)} ${repo.name}`);
  }
}

await Promise.all(Array.from({ length: CONCURRENCY }, worker));

const available = [...entries.values()].filter((e) => e.cloned).length;
console.log(`Done: ${available}/${entries.size} repositories available.`);
if (failures.length) {
  console.log(`Failed (run the command again to retry):\n  ${failures.join('\n  ')}`);
}
`````

### `tsconfig.app.json`

`````json
/* To learn more about Typescript configuration file: https://www.typescriptlang.org/docs/handbook/tsconfig-json.html. */
/* To learn more about Angular compiler options: https://angular.dev/reference/configs/angular-compiler-options. */
{
  "extends": "./tsconfig.json",
  "compilerOptions": {
    "types": []
  },
  "include": [
    "src/**/*.ts"
  ],
  "exclude": [
    "src/**/*.spec.ts"
  ]
}
`````

### `tsconfig.json`

`````json
/* To learn more about Typescript configuration file: https://www.typescriptlang.org/docs/handbook/tsconfig-json.html. */
/* To learn more about Angular compiler options: https://angular.dev/reference/configs/angular-compiler-options. */
{
  "compileOnSave": false,
  "compilerOptions": {
    "noImplicitOverride": true,
    "noPropertyAccessFromIndexSignature": true,
    "noImplicitReturns": true,
    "noFallthroughCasesInSwitch": true,
    "skipLibCheck": true,
    "isolatedModules": true,
    "experimentalDecorators": true,
    "importHelpers": true,
    "target": "ES2022",
    "module": "preserve"
  },
  "angularCompilerOptions": {
    "enableI18nLegacyMessageIdFormat": false,
    "strictInjectionParameters": true,
    "strictInputAccessModifiers": true
  },
  "files": [],
  "references": [
    {
      "path": "./tsconfig.app.json"
    },
    {
      "path": "./tsconfig.spec.json"
    }
  ]
}
`````

### `tsconfig.spec.json`

`````json
/* To learn more about Typescript configuration file: https://www.typescriptlang.org/docs/handbook/tsconfig-json.html. */
/* To learn more about Angular compiler options: https://angular.dev/reference/configs/angular-compiler-options. */
{
  "extends": "./tsconfig.json",
  "compilerOptions": {
    "types": [
      "vitest/globals"
    ]
  },
  "include": [
    "src/**/*.d.ts",
    "src/**/*.spec.ts"
  ]
}
`````
