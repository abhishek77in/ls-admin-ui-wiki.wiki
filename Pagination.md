![Screenshot 2024-01-08 at 4 35 40 PM](https://github.com/abhishek77in/ls-admin-ui-wiki/assets/56148328/7bcc1c3e-b2b7-483e-aefc-24faa7d33ba7)

### Pagination without page numbers
```haml
.flex.justify-end
  %ul.inline-flex.items-center.-space-x-px
    %li
      %a.inline-flex.align-center.text-sm.py-2.px-3.ml-0.leading-tight.text-slate-500.bg-white.rounded-l-lg.border.border-slate-300.hover:bg-slate-100.hover:text-slate-700{:href => '' }
        = raw chevron_left_icon('h-5 w-5 mr-1')
        Previous

    %li
      %a.inline-flex.align-center.text-sm.py-2.px-3.leading-tight.text-slate-500.bg-white.rounded-r-lg.border.border-slate-300.hover:bg-slate-100.hover:text-slate-700{:href => ''}
        Next
        = raw chevron_right_icon('h-5 w-5 ml-1')
```
