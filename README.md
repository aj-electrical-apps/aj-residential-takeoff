# AJ Residential Takeoff

Residential electrical takeoff for AJ Electrical. Built on AJ Takeoff (v152): upload plans, name sheets, set scale, measure, draw runs, jobs, sign-in, team saving, Admin page, count sheet, bid sheet and proposal all work the same.

What's residential:
- **Toolbox:** every item on the residential pricing sheet (Master Copy - Residential pricing sheet) as a drawn symbol. Symbols come from Barn Electrical Pro; puck, pendant, chandelier, under-cabinet, lighted mirror, floor receptacle and switched receptacle were drawn new in the same style. The commercial toolbox is still there under "Commercial items".
- **Price & bid → Residential price:** every residential symbol on every sheet × the sheet's price (labor + material), with man hours, labor and material split out. Type over a quantity or price for one job, add lines, take a discount, print or copy.

It's a single static page (`index.html`), with no build step. Vercel serves it as-is. The api folder, Blob saving, sign-in (`SESSION_SECRET`) and the Drive backup script work the same way as AJ Takeoff; give this site its own Vercel project and Blob store.

**Mark installed (field install tracking):** the crew lead taps **✓ Mark installed**, then taps each light, receptacle, switch or linear run as it goes in, and it turns green (tap again to undo). **Installed** shows, for the whole job, how many of each item are installed and how many are left (runs in feet), and the number on the button drops as items are marked off. The taps save online in the job's field layer (`team/field/<job>/`), never in the estimate, so the PM and office see them within a minute. Only positions with **Mark items installed** (Admin page; on for Superintendent and Foreman by default) can tap; everyone can see progress.

**Draw a house from scratch (v45):** no plans? **Draw a house** (top bar, or the start screen) makes a blank sheet at 1/4" = 1' with the house's outside walls. The **Draw the house** tools (2D only, from Barn Electrical Pro, no 3D yet) draw walls with a real thickness (type a length for an exact wall), rooms (name + size + sq ft), doors, sliding doors, garage doors, windows and openings that sit in a wall and move with it, stairs, porches, columns, dimensions, room names and notes. **+ Add a floor** makes the next floor with the same outside walls. The drawing is kept on the sheet (`design` in its details), so symbols, runs, counts, the bid and PDFs work on it like on uploaded plans.

**Testing changes safely:** every pull request gets a test copy (Vercel preview link) with its own TEST-only data store, its own sign-in secret and a Test Admin login. A safety check turns a preview off if it ever points at the live data. See [TESTING.md](TESTING.md) for the steps: open the test link, try the change, say "dp", and Instant Rollback.
