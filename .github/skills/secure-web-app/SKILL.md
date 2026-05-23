---
name: secure-web-app
description: セキュアなWebアプリケーションを構築する。IPA「安全なウェブサイトの作り方」チェックリストに準拠し、SQLインジェクション、XSS、CSRF、セッション管理、OSコマンドインジェクション、ディレクトリトラバーサル、HTTPヘッダインジェクション、メールヘッダインジェクション、クリックジャッキング、バッファオーバーフロー、アクセス制御・認可制御の全11カテゴリのセキュリティ対策を網羅する。「セキュリティ対策」「セキュアなWebアプリ」「脆弱性対策」「安全なWebサイト」「IPAチェックリスト」「SQLインジェクション対策」「XSS対策」「CSRF対策」「セッション管理」「認可制御」で発火。
---

# Secure Web App

IPA「安全なウェブサイトの作り方 改訂第7版」チェックリストに準拠した、セキュアな Web アプリケーションを構築するためのスキル。

## When to Use

- 新しい Web アプリケーションをセキュアに構築するとき
- 既存の Web アプリケーションのセキュリティを強化・レビューするとき
- セキュリティチェックリストに準拠した実装を行いたいとき
- SQLインジェクション、XSS、CSRF などの脆弱性対策を実装するとき
- 認証・認可・セッション管理を設計・実装するとき

## Quick Start

1. アプリケーションの構成（言語・フレームワーク）を確認する
2. 以下のチェックリストに沿って各セキュリティ対策を実装する
3. 実装後、チェックリストで漏れがないか確認する

## Guidelines

### 全般

- **根本的解決**（必須）を優先し、**保険的対策**（推奨）も可能な限り実装する
- フレームワークが提供するセキュリティ機能を最大限活用する
- セキュリティ対策はアプリケーション層だけでなくインフラ層も含めて考慮する
- エラーメッセージには内部情報（スタックトレース、SQL文など）を含めない

---

### 1. SQLインジェクション対策

#### 根本的解決（必須）
- SQL文の組み立ては**全てプレースホルダ（パラメータバインド）**で実装する
- 文字列連結で SQL を組み立てる場合は、変数をリテラルとして正しく構成する（エスケープ処理）
- パラメータに SQL 文を直接指定できる仕様にしない
- データベースアカウントには**最小権限の原則**を適用する（SELECT のみ必要なら SELECT のみ付与）

#### 保険的対策（推奨）
- エラーメッセージをそのままブラウザに表示しない（DB エラーの詳細を隠す）

#### 実装パターン
```javascript
// NG: 文字列連結
const query = `SELECT * FROM users WHERE id = '${userId}'`;

// OK: プレースホルダ
const query = 'SELECT * FROM users WHERE id = ?';
db.query(query, [userId]);
```

---

### 2. OSコマンド・インジェクション対策

#### 保険的対策（必須）
- **シェルを起動できる言語機能の利用を避ける**（`exec()`, `system()`, `eval()` 等）
- やむを得ず使う場合は、引数を構成する全ての変数に対してホワイトリストチェックを行い、許可した処理のみ実行する

#### 実装パターン
```javascript
// NG: シェル実行
const { exec } = require('child_process');
exec(`ls ${userInput}`);

// OK: シェルを介さない方法、またはホワイトリスト
const { execFile } = require('child_process');
execFile('/bin/ls', [sanitizedPath]);
```

---

### 3. ディレクトリ・トラバーサル対策

#### 根本的解決（必須）
- 外部からのパラメータでサーバ内のファイル名を**直接指定する実装を避ける**
- ファイルを開く際は**固定のディレクトリを指定**し、ファイル名にディレクトリ名（`../` 等）が含まれないようにする
- ファイル名のバリデーションチェックを行う（英数字とハイフン・アンダースコアのみ許可など）

#### 保険的対策（推奨）
- サーバ内のファイルへのアクセス権限を正しく設定する（最小権限）

#### 実装パターン
```javascript
// NG: ユーザー入力をそのままパスに使用
const filePath = `/uploads/${req.params.filename}`;

// OK: パス正規化＋ベースディレクトリチェック
const path = require('path');
const baseDir = '/uploads';
const filePath = path.resolve(baseDir, req.params.filename);
if (!filePath.startsWith(baseDir)) {
  throw new Error('Invalid file path');
}
```

---

### 4. セッション管理

#### 根本的解決（必須）
- セッション ID を**推測困難なもの**にする（暗号論的擬似乱数生成器を使用）
- セッション ID を**URL パラメータに格納しない**（Cookie を使用）
- HTTPS 通信で利用する Cookie には **`Secure` 属性**を付与する
- ログイン成功後に**新しいセッションを開始する**（セッション固定攻撃対策）
- ログイン成功後に既存セッション ID とは別に秘密情報を発行し、ページ遷移ごとに確認する

#### 保険的対策（推奨）
- セッション ID を固定値にしない
- Cookie の有効期限を適切に設定する（長すぎない）

#### 実装パターン
```javascript
// Express + express-session の例
app.use(session({
  secret: crypto.randomBytes(32).toString('hex'),
  name: 'sessionId',
  cookie: {
    secure: true,      // HTTPS のみ
    httpOnly: true,     // JavaScript からアクセス不可
    sameSite: 'strict', // CSRF 対策
    maxAge: 30 * 60 * 1000 // 30分
  },
  resave: false,
  saveUninitialized: false
}));

// ログイン成功後にセッション再生成
req.session.regenerate((err) => {
  req.session.userId = user.id;
});
```

---

### 5. クロスサイト・スクリプティング（XSS）対策

#### 根本的解決（必須）
- Web ページに出力する**全ての要素にエスケープ処理**を施す（`<`, `>`, `&`, `"`, `'`）
- URL を出力するときは `http://` または `https://` で始まる URL のみ許可する（`javascript:` スキーム排除）
- `<script>...</script>` 要素の内容を動的に生成しない
- スタイルシートを任意のサイトから取り込めるようにしない
- 入力された HTML テキストから構文解析木を作成し、スクリプトを含まない必要な要素のみ抽出する（HTML 入力を許可する場合）
- HTTP レスポンスヘッダの `Content-Type` に**charset を明示指定**する

#### 保険的対策（推奨）
- 入力値の内容チェック（バリデーション）を行う
- 入力された HTML テキストからスクリプトに該当する文字列を排除する
- Cookie に **`HttpOnly` 属性**を付与し、TRACE メソッドを無効化する
- セキュリティ関連レスポンスヘッダを設定する（`Content-Security-Policy`, `X-Content-Type-Options: nosniff` 等）

#### 実装パターン
```javascript
// レスポンスヘッダ設定（helmet 使用の例）
const helmet = require('helmet');
app.use(helmet());
app.use(helmet.contentSecurityPolicy({
  directives: {
    defaultSrc: ["'self'"],
    scriptSrc: ["'self'"],
    styleSrc: ["'self'"],
    imgSrc: ["'self'", 'data:'],
  }
}));

// テンプレートエンジンの自動エスケープ機能を有効化
// EJS: <%- %> ではなく <%= %> を使用
// React: JSX はデフォルトでエスケープされる（dangerouslySetInnerHTML を避ける）
```

---

### 6. CSRF（クロスサイト・リクエスト・フォージェリ）対策

#### 根本的解決（必須）
- 処理実行ページを POST メソッドでアクセスし、**hidden パラメータに CSRF トークン**を挿入。実行ページでトークンを検証する
- 処理実行直前に**再度パスワード入力**を求める（重要な操作の場合）
- **Referer ヘッダ**を検証し、正しいリンク元からのリクエストのみ処理する

#### 保険的対策（推奨）
- 重要な操作実行時に、登録済みメールアドレスへ通知メールを自動送信する

#### 実装パターン
```javascript
// CSRF トークン（csurf ミドルウェアの例）
const csrf = require('csurf');
app.use(csrf({ cookie: true }));

// フォームにトークンを埋め込む
app.get('/form', (req, res) => {
  res.render('form', { csrfToken: req.csrfToken() });
});
// <input type="hidden" name="_csrf" value="<%= csrfToken %>">
```

---

### 7. HTTPヘッダ・インジェクション対策

#### 根本的解決（必須）
- ヘッダの出力を直接行わず、フレームワーク・言語が提供する**ヘッダ出力用 API** を使用する
- ヘッダ出力用 API が利用できない場合は、**改行コードを許可しない**よう適切に処理する

#### 保険的対策（推奨）
- 外部からの入力について**改行コード（`\r`, `\n`）を削除**する

#### 実装パターン
```javascript
// NG: ヘッダ値に外部入力を直接セット
res.setHeader('Location', userInput);

// OK: 改行コードを除去してからセット
const sanitized = userInput.replace(/[\r\n]/g, '');
res.redirect(sanitized);
```

---

### 8. メールヘッダ・インジェクション対策

#### 根本的解決（必須）
- メールヘッダを**固定値**にして、外部からの入力は全てメール本文に出力する
- 言語・フレームワークの**メール送信用 API** を使用する
- HTML で宛先を指定しない（hidden フィールドに宛先を入れない）

#### 保険的対策（推奨）
- 外部からの入力について**改行コードを削除**する

---

### 9. クリックジャッキング対策

#### 根本的解決（必須）
- HTTP レスポンスヘッダに **`X-Frame-Options: DENY`** または **`SAMEORIGIN`** を設定する
- 重要な処理の前に再度パスワード入力を求める

#### 保険的対策（推奨）
- 重要な処理はマウスのみで完結できないようにする（確認入力を必須にする）

#### 実装パターン
```javascript
// helmet で設定
app.use(helmet.frameguard({ action: 'deny' }));

// または直接設定
app.use((req, res, next) => {
  res.setHeader('X-Frame-Options', 'DENY');
  next();
});
```

---

### 10. バッファオーバーフロー対策

#### 根本的解決（必須）
- **直接メモリにアクセスできない言語**（JavaScript, Python, Java, Go 等）で記述する
- C/C++ など低レベル言語を使う部分は最小限にする
- 脆弱性が修正された**最新バージョンのライブラリ**を使用する

---

### 11. アクセス制御・認可制御

#### 根本的解決（必須）
- 認証が必要なページには**パスワード等の秘密情報による認証機能**を設ける
- 認証に加えて**認可制御**を実装し、ログイン中の利用者が他人になりすましてアクセスできないようにする

#### 実装パターン
```javascript
// 認証ミドルウェア
function requireAuth(req, res, next) {
  if (!req.session.userId) {
    return res.status(401).json({ error: 'Authentication required' });
  }
  next();
}

// 認可ミドルウェア（リソース所有者チェック）
async function requireOwnership(req, res, next) {
  const resource = await Resource.findById(req.params.id);
  if (!resource || resource.ownerId !== req.session.userId) {
    return res.status(403).json({ error: 'Forbidden' });
  }
  next();
}

app.put('/api/posts/:id', requireAuth, requireOwnership, updatePost);
```

---

## セキュリティチェックリスト（実装後の確認用）

実装完了後、以下を全て確認すること：

| # | カテゴリ | 根本的解決 | 保険的対策 |
|---|---------|-----------|-----------|
| 1 | SQLインジェクション | プレースホルダ使用 / 最小権限DB | エラー非表示 |
| 2 | OSコマンドインジェクション | シェル起動回避 / ホワイトリスト | — |
| 3 | ディレクトリトラバーサル | 固定ディレクトリ / ファイル名チェック | アクセス権限設定 |
| 4 | セッション管理 | 推測困難ID / Cookie使用 / Secure属性 / 再生成 | 有効期限設定 |
| 5 | XSS | エスケープ / URL検証 / charset指定 / CSP | HttpOnly / 入力チェック |
| 6 | CSRF | トークン / パスワード再確認 / Referer検証 | 操作通知メール |
| 7 | HTTPヘッダインジェクション | ヘッダ出力API使用 | 改行コード削除 |
| 8 | メールヘッダインジェクション | ヘッダ固定 / 送信API使用 | 改行コード削除 |
| 9 | クリックジャッキング | X-Frame-Options / パスワード再確認 | マウスのみ操作不可 |
| 10 | バッファオーバーフロー | メモリ安全言語 / ライブラリ更新 | — |
| 11 | アクセス制御・認可 | 認証機能 / 認可制御 | — |

## References

- [IPA セキュリティチェックリスト（原本）](./references/ipa-security-checklist.md)
- [IPA「安全なウェブサイトの作り方」](https://www.ipa.go.jp/security/vuln/websecurity/)
