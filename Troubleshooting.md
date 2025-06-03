# 🛠️ Troubleshooting

Having problems with the GemstonePlugin?  
Here are solutions to common issues, and tips for getting help!

---

## 🚫 The Plugin Isn’t Loading

- **Check server version:**  
  The plugin is built for **PaperMC 1.21.1**. It may not work on older server versions, or on non-Paper forks (like Spigot or Bukkit).
- **Verify installation:**  
  Place `GemstonePlugin.jar` in your server’s `plugins` folder and restart the server.
- **Check console for errors:**  
  Look for errors mentioning missing dependencies, Java version, or API mismatches.
- **Java version:**  
  Make sure your server is running Java 17 or higher (Java 21 is recommended for Minecraft 1.21).

---

## ❗ Commands Aren’t Working

- **Not OP or missing permissions:**  
  All admin commands require OP by default. If using a permissions plugin (e.g. LuckPerms), ensure you have the correct permissions (see [Commands and Admin Tools](Commands-and-Admin-Tools)).
- **Check command spelling and syntax:**  
  Use `/help` or see the [Commands and Admin Tools](Commands-and-Admin-Tools) page for correct usage.
- **Plugin not loaded:**  
  Use `/plugins` to check if GemstonePlugin is green (enabled) in your plugin list.

---

## 🧩 Items Aren’t Working as Expected

- **Bound Gemstones:**  
  Remember, you must use a Gemstone Binder in an anvil with a gemstone to get a Bound Gemstone. Bound Gemstones cannot be dropped, traded, or removed from your inventory.
- **Gemstone Randomizer:**  
  Right-click to receive a random gemstone. If nothing happens, ensure you have the correct item and are not in creative mode.
- **Recipes not working:**  
  Double-check the [Crafting Recipes](Crafting-Recipes) page for correct ingredients and item layouts.

---

## 🛡️ Deathban/Revive Book Issues

- **Deathban not applying/removing:**  
  Ensure you have the required permissions for `/deathban` and `/removedeathban`.
- **Revive Book not working:**  
  Make sure you received the correct item and are using it as described.

---

## 🔄 Reloading & File Issues

- **Reloading revive file:**  
  Use `/reloadrevivefile` to reload the revive book data. If you see errors, check the console for details.

---

## 🐞 Found a Bug?

If you encounter a bug or crash:
1. Check for error messages in the server console and copy them.
2. Make sure you’re using the latest version of the plugin.
3. [Open an issue on GitHub](https://github.com/vihaanvp/gemstone-plugin/issues) with:
    - Your server version (PaperMC, version number)
    - Java version
    - What you did, what you expected, and what happened
    - Any relevant console errors

---

## 💬 Need More Help?

- Check the [FAQ](FAQ) and other wiki pages for answers.
- Still stuck? [Open an issue](https://github.com/vihaanvp/gemstone-plugin/issues) or ask in the community.

---

Return to [Home](Home)