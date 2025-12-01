<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Catering Stock</title>
  <meta name="viewport" content="width=device-width,initial-scale=1.0">
</head>
<body style="font-family:sans-serif;padding:10px;background:#f2f2f2;">
  <h2>Catering Store Stock</h2>

  <!-- Add item form -->
  <div style="background:#fff;padding:8px;margin-bottom:10px;border-radius:4px;">
    <div>
      <input id="name" placeholder="Item name" style="width:100%;margin-bottom:5px;">
    </div>
    <div>
      <input id="qty" type="number" step="0.01" placeholder="Quantity" style="width:48%;margin-bottom:5px;">
      <input id="unit" placeholder="Unit (kg/L/pcs)" style="width:48%;margin-left:4%;">
    </div>
    <button onclick="addItem()" style="width:100%;padding:6px;margin-top:4px;">Add / Update Item</button>
  </div>

  <!-- Items list -->
  <div id="listBox" style="background:#fff;padding:8px;border-radius:4px;">
    <div id="listEmpty">No items yet.</div>
    <div id="list"></div>
  </div>

<script>
  let items = [];
  const KEY = "catering_stock_simple";

  function load() {
    try {
      items = JSON.parse(localStorage.getItem(KEY) || "[]");
    } catch(e) {
      items = [];
    }
  }

  function save() {
    localStorage.setItem(KEY, JSON.stringify(items));
  }

  function render() {
    const box = document.getElementById("list");
    const empty = document.getElementById("listEmpty");
    box.innerHTML = "";

    if (!items.length) {
      empty.style.display = "block";
      return;
    } else {
      empty.style.display = "none";
    }

    items.forEach((it, i) => {
      const div = document.createElement("div");
      div.style.padding = "6px 0";
      div.style.borderBottom = "1px solid #ddd";

      const name = document.createElement("div");
      name.textContent = it.name + " - " + it.qty + " " + it.unit;
      name.style.fontWeight = "bold";

      const btnBox = document.createElement("div");
      btnBox.style.marginTop = "4px";

      const btnIn = document.createElement("button");
      btnIn.textContent = "IN";
      btnIn.style.marginRight = "4px";
      btnIn.onclick = function(){ move(i, true); };

      const btnOut = document.createElement("button");
      btnOut.textContent = "OUT";
      btnOut.style.marginRight = "4px";
      btnOut.onclick = function(){ move(i, false); };

      const btnDel = document.createElement("button");
      btnDel.textContent = "DEL";
      btnDel.onclick = function(){ delItem(i); };

      btnBox.appendChild(btnIn);
      btnBox.appendChild(btnOut);
      btnBox.appendChild(btnDel);

      div.appendChild(name);
      div.appendChild(btnBox);
      box.appendChild(div);
    });
  }

  function addItem() {
    const name = document.getElementById("name").value.trim();
    const qty = parseFloat(document.getElementById("qty").value) || 0;
    const unit = document.getElementById("unit").value.trim() || "pcs";

    if (!name) {
      alert("Item name likho.");
      return;
    }

    const idx = items.findIndex(x => x.name.toLowerCase() === name.toLowerCase());
    if (idx >= 0) {
      items[idx].qty = qty;
      items[idx].unit = unit;
    } else {
      items.push({ name, qty, unit });
    }

    save();
    render();

    document.getElementById("qty").value = "";
  }

  function move(index, isIn) {
    const it = items[index];
    const action = isIn ? "IN (add)" : "OUT (remove)";
    const val = prompt("Quantity " + action + " for " + it.name + " (" + it.unit + "):", "1");
    if (val === null) return;
    const amount = parseFloat(val);
    if (isNaN(amount) || amount <= 0) {
      alert("Galat quantity.");
      return;
    }

    if (isIn) {
      it.qty = (parseFloat(it.qty) || 0) + amount;
    } else {
      let current = parseFloat(it.qty) || 0;
      if (amount > current) {
        if (!confirm("Itni quantity available nahi hai. Zero karna hai?")) return;
        it.qty = 0;
      } else {
        it.qty = current - amount;
      }
    }

    save();
    render();
  }

  function delItem(index) {
    if (!confirm("Item delete karna hai?")) return;
    items.splice(index, 1);
    save();
    render();
  }

  load();
  render();
</script>
</body>
</html>
