**Q:** Why does options/preferences page keep showing or startup?

**A:** In versions prior to 3.3, your preferences are stored as a cookie in Firefox and cookies are being cleared on startup.  Either disable clearing cookies or exclude the clearing of the auto-sort-bookmarks cookie.  Starting in version 3.3, preferences are no longer stored as a cookie.

On Wed, Mar 14, 2018 at 1:28 AM, Connect wrote:
`Today I did some testing and found that I’m sure that Ccleaner is the source of the problem – but I also found a cookie`
`54cd1d42-a605-426f-b906-a5e1b6f07d8c which when I added it to the list of Ccleaner’s ‘Cookies to keep’ stopped the`
`problem.`
