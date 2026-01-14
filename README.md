# note

A simple CLI tool to quickly append notes to a Notion page from your terminal.

## Why?

Sometimes you just want to jot down a quick thought without opening Notion, finding the page, clicking, typing, etc. This lets you do:

```bash
note "Remember to buy milk"
```

And it's instantly added to your Notion page.

## Setup

### 1. Create a Notion Integration

1. Go to [notion.so/my-integrations](https://www.notion.so/my-integrations)
2. Click "New integration"
3. Name it and select your workspace
4. Copy the "Internal Integration Secret" (starts with `ntn_`)

### 2. Get Your Page ID

1. Open the Notion page you want to append notes to
2. Copy the URL — it looks like:
   ```
   https://www.notion.so/yourname/Page-Name-abc123def456...
   ```
3. The page ID is the 32-character string at the end

### 3. Connect Integration to Your Page

1. Open your Notion page
2. Click `...` (top right) → Connections → Add your integration

### 4. Install the Script

```bash
# Clone the repo
git clone https://github.com/halvis82/notion-note.git
cd notion-note

# Make it executable and add to PATH
chmod +x note
ln -s "$(pwd)/note" ~/.local/bin/note

# Make sure ~/.local/bin is in your PATH (add to ~/.zshrc or ~/.bashrc)
export PATH="$HOME/.local/bin:$PATH"
```

### 5. Configure

Run `note` once — it will create a config file and show instructions:

```bash
note
```

Edit the config at `~/.config/notion-note/settings.json`:

```json
{
  "api_key": "ntn_your_secret_here",
  "page_id": "your_32_char_page_id",
  "bullet_points": false
}
```

| Setting | Description |
|---------|-------------|
| `api_key` | Your Notion integration secret |
| `page_id` | The page to append notes to |
| `bullet_points` | `true` for bullet points, `false` for plain paragraphs |

## Usage

```bash
note "Your note here"
```

Output:
```
Note added to "Random notes" (1.23s)
```

## License

MIT
