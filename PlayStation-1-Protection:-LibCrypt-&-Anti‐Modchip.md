## Understanding Disc Protections: Anti-Modchip vs. LibCrypt

### 1. Anti-Modchip Protection (Software)
*   **Mechanism:** Software code within the game that detects if a modchip is active after the initial boot.
*   **PsNee implementation:** PsNee is a stealth chip that uses precise timing for code injections. It stops sending data as soon as the console no longer requests it, preventing software detection.

### 2. LibCrypt Protection (Physical/Data)
*   **Mechanism:** A 16-bit Digital ID stored in the Sub-Channel Q of the original disc. This is a data-level check, not a chip-level check.
*   **PsNee limitation:** PsNee cannot bypass LibCrypt checks.
*   **Solutions:**
    1.  **ISO Patching:** Applying a PPF patch to the game image before burning.
    2.  **Burning Speed:** Burning the disc at a low speed (1x to 4x) can sometimes preserve enough sub-channel data to pass the check without a patch, depending on the burner's quality.

### Regional Differences
*   **NTSC-J:** Protections introduced in late 1998.
*   **PAL:** Wide use of LibCrypt (LC1 to LC4) starting in 1999.
*   **NTSC-U/C:** Primarily used Anti-Modchip v2; LibCrypt is rare in this region.

> [!TIP]
> If a game boots but has bugs (such as the controller being disabled), LibCrypt is likely the cause.

Protected Games [PAL](https://github.com/kalymos/PsNee/wiki/Protected-Games-%5BPAL%5D)  
Protected Games [NTSC J](https://github.com/kalymos/PsNee/wiki/Protected-Games-%5BNTSC-J%5D)  
Protected Games [NTSC U/C](https://github.com/kalymos/PsNee/wiki/Protected-Games-%5BNTSC-U%7CC%5D)  
