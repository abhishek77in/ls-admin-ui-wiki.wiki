
![Screenshot 2023-12-13 at 4 18 11 PM](https://github.com/abhishek77in/ls-admin-ui-wiki/assets/56148328/71d46ffe-3253-4c21-b5bd-7a9f89ca4996)
Using alpine JS the below code can be used to open modal on click of button.

```haml
%div.inline-flex{"x-data" => "{ modalOpen: false }"} 
  %button.btn.btn-base.btn-primary.focus:ring-indigo-300.focus:border-indigo-500.focus:ring-offset-0.focus:ring{"@click" => "modalOpen = true"}
    Open modal
  
  %template{"x-teleport" => "body"}
    .fixed.inset-0.z-50.overflow-y-auto{"x-show" => "modalOpen"}
      .flex.items-end.justify-center.min-h-screen.px-4.text-center.md:items-center.sm:block.sm:p-0
        .fixed.inset-0.transition-opacity.bg-slate-500.bg-opacity-40{"x-cloak" => "", "@click" => "modalOpen = false", "x-show" => "modalOpen", "x-transition:enter" => "transition ease-out duration-300 transform", "x-transition:enter-start" => "opacity-0", "x-transition:enter-end" => "opacity-100", "x-transition:leave" => "transition ease-in duration-200 transform", "x-transition:leave-start" => "opacity-100", "x-transition:leave-end" => "opacity-0"}
        .inline-block.w-full.max-w-lg.my-20.overflow-hidden.text-left.transition-all.transform.bg-white.rounded-lg.shadow-xl.2xl:max-w-2xl{"x-cloak" => "", "x-show" => "modalOpen", "x-transition:enter" => "transition ease-out duration-300 transform", "x-transition:enter-end" => "opacity-100 translate-y-0 sm:scale-100", "x-transition:enter-start" => "opacity-0 translate-y-4 sm:translate-y-0 sm:scale-95", "x-transition:leave" => "transition ease-in duration-200 transform", "x-transition:leave-end" => "opacity-0 translate-y-4 sm:translate-y-0 sm:scale-95", "x-transition:leave-start" => "opacity-100 translate-y-0 sm:scale-100"}
          .max-w-3xl.border.border-slate-300.rounded-lg.shadow-sm
            .bg-gray-50.border-b.border-gray-200.p-6.rounded-tl-lg.rounded-tr-lg
              .flex.items-center
                -# Heading container
                %h1.text-xl.font-semibold.text-gray-700 Modal heading
                .ml-auto
                  %button.focus:ring-indigo-300.focus:ring-offset-0.focus:ring.rounded-md{"@click" => "modalOpen = false"}
                    %svg.w-6.h-6{:fill => "none", :height => "24", :viewbox => "0 0 24 24", :width => "24", :xmlns => "http://www.w3.org/2000/svg"}
                      %path{:d => "M6 18L18 6M6 6L18 18", :stroke => "#374151", "stroke-linecap" => "round", "stroke-linejoin" => "round", "stroke-width" => "2"}
            
            -# Body container
            .px-6.py-4.bg-white
              .flex.items-center.mb-4
                .w-28
                  %label.text-sm.text-gray-700.font-medium Label
                .flex-grow
                  %input.w-full.border.border-slate-300.rounded.py-2.pl-3.text-sm.text-gray-900{:placeholder => "Type here", :type => "text"}/
            
            -# Footer
            .bg-gray-50.border-t.border-gray-200.p-6.rounded-bl-lg.rounded-br-lg
              .flex.justify-end
                %button.btn.btn-base.btn-primary.focus:ring-indigo-300.focus:border-indigo-500.focus:ring-offset-0.focus:ring Save