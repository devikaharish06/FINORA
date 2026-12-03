# FINORA Step 10 – Charts & Reports
1. Copy the `src` folder from this zip into your finora folder (merge; no existing file is overwritten).
2. In PowerShell, inside Downloads\finora:  npm install recharts
3. In your router/App file: import Reports from './features/reports/Reports' and use <Reports /> for the Reports route instead of the placeholder.
4. If your Supabase client is not at src/lib/supabase.ts (named export `supabase`), edit the import at the top of useReportData.ts.
5. npm run dev
