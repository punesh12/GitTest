# Bug Notes (Short)

## 1) Dropdown crash
- **File:** `src/components/ui/dropdown/Dropdown.tsx`
- **Cause:** Used `&` instead of `&&` in click-outside condition.
- **Impact:** Can crash with `null.contains(...)`.
- **Fix:** Replaced `&` with `&&`.

## 2) Dashboard component typo
- **File:** `src/pages/Dashboard/Home.tsx`
- **Cause:** Imported `MonthlySalesChart` but rendered `MonthlySalesChat`.
- **Impact:** Compile/type error.
- **Fix:** Changed to `<MonthlySalesChart />`.

## 3) Dashboard layout typo
- **File:** `src/pages/Dashboard/Home.tsx`
- **Cause:** Tailwind typos: `gri` and `col-12`.
- **Impact:** Broken grid layout.
- **Fix:** `gri -> grid`, `col-12 -> col-span-12`.
