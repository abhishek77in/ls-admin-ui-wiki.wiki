![Screenshot 2024-01-08 at 3 57 18 PM](https://github.com/abhishek77in/ls-admin-ui-wiki/assets/56148328/bc99c250-8c74-46eb-aed1-4798a4a3fbf2)

-# Tabs
```haml
.ls-admin-filter-tabs
  //add .active in anchor tag for active element.
  %a.text-sm.px-3.py-2.inline-flex.items-center.rounded-md.active{href: ''}
    Pending
    %span.text-xs.ml-2.rounded-full.px-1.inline-flex.items-center.text-white.bg-slate-400
      0

  %a.text-sm.px-3.py-2.inline-flex.items-center.rounded-md{href: ''}
    Approved
    %span.text-xs.ml-2.rounded-full.px-1.inline-flex.items-center.text-white.bg-slate-400
      1

  %a.text-sm.px-3.py-2.inline-flex.items-center.rounded-md{href: ''}
    Rejected
    %span.text-xs.ml-2.rounded-full.px-1.inline-flex.items-center.text-white.bg-slate-400
      1
```