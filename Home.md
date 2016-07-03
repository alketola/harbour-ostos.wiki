Welcome to the harbour-ostos wiki!

This is an initial Wiki page.

The project initiator is on summer leave now in summer 2016. Right at the moment the main contributor alketola will be on holiday at least for July 2016 and August 2016. There are also some hindering issues like home move (the project will stay here, however). If I get back to internet with my main desktop, or can manage to get things otherwise, I may get back even earlier.

The roadmap is to be done.
Changes to database should be done so that updating keeps user's data. Easier said than done, you'll have to leave old fields unchanged, add new fields to new tables, OR implement database conversion.

- There was a request for price counting / followup. Good idea, but it makes everything a bit more complicated. 
- Simplicity / clutter tradeoff: simple app or all the features.
- The database boilerplate code in dbaccess.js is a bit dumb, I admit. Surefire yes, performance could be maybe improved with prepared statements, or optimizing SQL access only to app startup and shutdown. At times I like to have both belt and suspenders, so Every Change Is a SQL access.
- The animation seems to clog in the middle, but it looks that some other apps have the problem too.
