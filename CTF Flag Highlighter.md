// 1. Lock onto the targets you selected
const selectedTargets = ea.getViewSelectedElements();
let textTargets = selectedTargets.filter(el => el.type === "text");

// 2. Smart Selection: If you clicked the box instead of the text, grab the text inside it!
if (textTargets.length === 0) {
selectedTargets.forEach(el => {
if (el.boundElements) {
const boundText = el.boundElements.find(b => b.type === "text");
if (boundText) {
const textEl = ea.getViewElements().find(t => t.id === boundText.id);
if (textEl) textTargets.push(textEl);
}
}
});
}

// 3. Abort if absolutely nothing valid is selected
if (textTargets.length === 0) {
new Notice("[!] ERROR: Please select a Text element or its Box. 💀");
return;
}

// 4. Move targets to the secure workbench
ea.copyViewElementsToEAforEditing(textTargets);

// 5. Inject terminal styling & logic
textTargets.forEach(el => {
const editedText = ea.getElement(el.id);

// A. Safely inject the flag symbol
const flagSymbol = "🚩 "; // ← CUSTOMIZE: change prefix symbol, e.g. "⚑ " or "FLAG: "
if (!editedText.originalText.startsWith(flagSymbol)) {
editedText.originalText = flagSymbol + editedText.originalText;
editedText.text = flagSymbol + editedText.text;
if (typeof editedText.rawText === "string") {
editedText.rawText = flagSymbol + editedText.rawText;
}
}

// B. Hack the text styling to Terminal Green & Code Font
editedText.strokeColor = "#00ff00"; // ← CUSTOMIZE: text color (hex)
editedText.fontFamily = 3; // ← CUSTOMIZE: 1 = Hand, 2 = Normal, 3 = Mono
editedText.textAlign = "center"; // ← CUSTOMIZE: "left" | "center" | "right"
editedText.verticalAlign = "middle";

// C. CRITICAL: Recalculate text size so the box wraps it perfectly!
ea.refreshTextElementSize(el.id);

// D. Hack the Background Box
if (editedText.containerId) {
// If it already has a box, just hack the existing box!
const container = ea.getViewElements().find(c => c.id === editedText.containerId);
if (container) {
ea.copyViewElementsToEAforEditing([container]);
const editedBox = ea.getElement(container.id);
editedBox.backgroundColor = "#000000"; // ← CUSTOMIZE: box fill color
editedBox.fillStyle = "solid";
editedBox.strokeColor = "#00ff00"; // ← CUSTOMIZE: box border color
editedBox.strokeWidth = 2; // ← CUSTOMIZE: border thickness in px
editedBox.roughness = 0;
editedBox.roundness = { type: 3 };
}
} else {
// If it does NOT have a box, draw a new one perfectly wrapped
ea.style.backgroundColor = "#000000"; // ← CUSTOMIZE: box fill color
ea.style.fillStyle = "solid";
ea.style.strokeColor = "#00ff00"; // ← CUSTOMIZE: box border color
ea.style.strokeWidth = 2; // ← CUSTOMIZE: border thickness in px
ea.style.roughness = 0;

    const padding = 20; // ← CUSTOMIZE: space between text and box edge (px)
    const boxId = ea.addRect(
      editedText.x - padding,
      editedText.y - padding,
      editedText.width + padding * 2,
      editedText.height + padding * 2
    );

    const boxEl = ea.getElement(boxId);
    boxEl.roundness = { type: 3 }; // Smooth rounded corners

    // Bind them together natively
    editedText.containerId = boxId;
    boxEl.boundElements = [{ type: "text", id: el.id }];

}
});

// 6. Deploy the payload back to the canvas
await ea.addElementsToView(false, true, false);
new Notice(`[+] SYSTEM OVERRIDE: Pwned ${textTargets.length} targets! 🏴‍☠️`);
