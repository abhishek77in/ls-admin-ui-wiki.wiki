![Screenshot 2023-12-14 at 1 20 58 PM](https://github.com/abhishek77in/ls-admin-ui-wiki/assets/56148328/ce16c75f-5671-42a5-9352-ee599fa8d50b)

### Normal table
```haml
.overflow-x-auto.shadow-sm.mb-4.rounded-lg.border.border-slate-200
  %table.w-full.text-xs.text-left.border-collapse.bg-white
    %thead.text-xs.leading-5.uppercase.border-b-1.border-slate-200.text-slate-500.bg-slate-50
      %tr.border-b.border-slate-200
        // To increase column width refer width classes on https://tailwindcss.com/docs/width
        %th.px-2.py-2.w-12.wsn.font-medium
          S.no
        %th.px-2.py-2.w-48.wsn.font-medium
          Name / Contact
        %th.px-2.py-2.w-60.wsn.font-medium
          Refered to
        %th.px-2.py-2.w-36.wsn.font-medium
          Date
        %th.px-2.py-2.w-36.wsn.font-medium
          Amount
        %th.px-2.py-2.w-40.wsn.font-medium
          UPI ID
        %th.px-2.py-2.w-40.wsn.font-medium
          Bank ref. no
        %th.px-2.py-2.w-12.wsn.font-medium
          Action

    %tbody.border-none.text-slate-700
      %tr.border-b.border-slate-200
        %td.px-2.py-2.wsn
          1
        %td.px-2.py-2.wsn.truncate.max-width-48
          lorem ipsum
        %td.px-2.py-2.wsn.truncate.max-width-44
          Alpha 
        %td.px-2.py-2.wsn.truncate.max-width-44
          10 dec
        %td.px-2.py-2.wsn
          500
        %td.px-2.py-2.wsn.truncate.max-width-44
          alpha@ybl
        %td.px-2.py-2.wsn.truncate.max-width-44
          BKID001235
        %td.px-2.py-2.wsn.truncate.max-width-44
          Paid
```