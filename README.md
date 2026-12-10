# LawMent — richboytech.com/law (static mirror)

Full offline mirror of https://richboytech.com/law/ — 53 pages, 15 MB.

## Preview

```
python -m http.server 8091 --bind 127.0.0.1 --directory <this folder>
```

Then open http://127.0.0.1:8091/

Do not open the .html files by double-clicking — assets and fonts need the server.

## Pages

- home, about-us, blog, blog-category/*, blog-details/* (11 posts)
- department, department-details/* (7), service, service-details/* (6)
- lawyers, lawyer-details/* (9), testimonial, faq, contact-us
- privacy-policy, terms-condition, login, register, forgot-password, client/payment

## Notes

- All `https://richboytech.com/law/...` URLs rewritten to relative paths.
- Font Awesome webfonts downloaded locally (23 files) so icons render offline.
- Laravel backend routes (create-appointment, newsletter-request, search-lawyer,
  set-language, set-currency, login POST) are not present — the forms render
  but have nowhere to submit.
- Missing upstream jQuery UI theme images 404 on the live site too.