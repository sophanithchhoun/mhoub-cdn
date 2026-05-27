# Mhoub Mobile Application - Static Recipe Content CDN

This repository serves as a cost-optimized, high-speed, and completely free static Content Delivery Network (CDN) for the **Mhoub (ម្ហូប)** mobile cooking application using **GitHub Pages**.

By serving content updates as static JSON patch files from this repository, the app avoids all expensive cloud database read/write operation costs, allowing infinite scalability for exactly **$0 server operational costs**.

---

## 📂 Repository Directory Structure

```text
mhoub-cdn/
  ├── README.md                 # Project documentation
  └── patches/                  # Incremental content update directory
        ├── patch_v1.json       # Initial seed recipes release (v1)
        └── patch_v2.json       # Future update patch releases (v2, v3, etc.)
```

---

## ⚡ How Content Versioning Sync Works

1. **Remote Config Check**: On app boot or resume, the Mhoub app queries Firebase Remote Config for the `current_recipe_version` key.
2. **Comparison**: It compares this value to the local Isar database `SyncMetadata.version`.
3. **Delta Sync Download**: If the remote version is newer, the app uses `Dio` to fetch the incremental delta patch file `patches/patch_v{version}.json` directly from this static CDN.
4. **Local Database Merge**: The recipes are parsed and transactionally written/updated inside the device's local offline-first Isar database.

---

## 🍳 Formatting A New Content Update

Whenever you want to release new recipe updates to your users:

1. Create a new patch file in the `patches/` folder named **`patch_v{X}.json`** (e.g. `patch_v2.json`, `patch_v3.json`), where `X` is the new version number.
2. Structure the JSON as an **array of recipe objects** matching the Isar schema:

```json
[
  {
    "id": "recipe_unique_string_id",
    "titleKhmer": "ឈ្មោះម្ហូបជាភាសាខ្មែរ",
    "titleEnglish": "Recipe English Title",
    "imageUrl": "https://example.com/cdn-image.jpg",
    "prepTimeMinutes": 30,
    "calories": 350,
    "difficulty": "ងាយស្រួល (Easy)",
    "ingredients": [
      "គ្រឿងផ្សំទី១ (Ingredient 1)",
      "គ្រឿងផ្សំទី២ (Ingredient 2)"
    ],
    "steps": [
      {
        "stepNumber": 1,
        "instructionKhmer": "ការណែនាំជំហានទី១ជាភាសាខ្មែរ",
        "instructionEnglish": "Step 1 English instructions."
      }
    ]
  }
]
```

3. Commit and push the file to your `main` branch:
   ```bash
   git add .
   git commit -m "feat: release recipe patch v2"
   git push origin main
   ```
4. Update the **`current_recipe_version`** parameter inside the **Firebase Console (Remote Config)** to match the new version number and publish! All Mhoub apps worldwide will fetch and merge the update on next boot completely automatically.
