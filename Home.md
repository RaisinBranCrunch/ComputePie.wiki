# Welcome to the ComputePie wiki!
> Test
***
	
	
```css .line-numbers
#button {
    border: none;
}
```

😄

```javascript .line-numbers

$(function () {

    $(".dateFields").datepicker({
        changeMonth: true,
        changeYear: true,
        showOn: "button",

        buttonImage: config.base+"/Assets/images/calendar.gif",
        buttonImageOnly: true
    });

    $(".birthdayField").datepicker({
        changeMonth: true,
        changeYear: true,
        showOn: "button",
        buttonImage: config.base + "/Assets/images/calendar.gif",
        yearRange: '-100:+0',
        buttonImageOnly: true

    });

    $(".birthdayField").mask('99/99/9999');

    $(".ssnField").mask("9999");
    $(".phoneField").mask("(999) 999-9999");
    $(".zipField").mask("99999?-9999");

    // will start help for active tab
    function startHelp() {
        var intro = introJs();
        var selectedTabHelpKey = $("#tabs li.ui-tabs-active").attr("data-help-key");
        // help array is attached to help link using key specifically for this page
        var hArr = $("#platsAdminHelpLink").data(selectedTabHelpKey);
        intro.setOptions({
            steps: hArr,
            skipLabel: "Exit"
        });
        intro.start();
    }

    // a few utility functions
    String.prototype.isInteger = function () {
        return parseint(this) == this;
    }

    String.prototype.isNumeric = function () {
        return !isNaN(parseFloat(this)) && isFinite(this);
    }

    // for this app, we want to intercept all ajax calls so we can show a wait indicator ("Prcoessing....")
    // to the user; just straight javascript that should work regardless of framework used to make call
    var configureAjaxIntercept = function (XHR) {
        "use strict";

        var open = XHR.prototype.open;
        var send = XHR.prototype.send;

        XHR.prototype.open = function (method, url, async, user, pass) {
            this._url = url;
            open.call(this, method, url, async, user, pass);
        };

        XHR.prototype.send = function (data) {
            var self = this;
            var oldOnReadyStateChange;
            var url = this._url;

            $("#processingTabMessage").show();

            function onReadyStateChange() {
                $("#processingTabMessage").fadeOut('slow');
                if (self.readyState == 4 /* complete */) {

                }
                if (oldOnReadyStateChange) {
                    oldOnReadyStateChange();
                }
            }

            /* Set xhr.noIntercept to true to disable the interceptor for a particular call */
            if (!this.noIntercept) {
                if (this.addEventListener) {
                    this.addEventListener("readystatechange", onReadyStateChange, false);
                } else {
                    oldOnReadyStateChange = this.onreadystatechange;
                    this.onreadystatechange = onReadyStateChange;
                }
            }

            send.call(this, data)

        }
    }
    // ...and so do it
    configureAjaxIntercept(window.XMLHttpRequest);


    // this is a plug-in for jQuery datatables -- it provides a way to set the delay before
    // submitting an ajax request for data when a user is typing search criteria in the search box
    jQuery.fn.dataTableExt.oApi.fnSetFilteringDelay = function (oSettings, iDelay) {
        var _that = this;

        if (iDelay === undefined) {
            iDelay = 250;
        }

        this.each(function (i) {
            $.fn.dataTableExt.iApiIndex = i;
            var
                $this = this,
                oTimerId = null,
                sPreviousSearch = null,
                anControl = $('input', _that.fnSettings().aanFeatures.f);

            anControl.unbind('keyup').bind('keyup', function () {
                var $$this = $this;

                if (sPreviousSearch === null || sPreviousSearch != anControl.val()) {
                    window.clearTimeout(oTimerId);
                    sPreviousSearch = anControl.val();
                    oTimerId = window.setTimeout(function () {
                        $.fn.dataTableExt.iApiIndex = i;
                        _that.fnFilter(anControl.val());
                    }, iDelay);
                }
            });

            return this;
        });
        return this;
    };

    $(".jQuerytabs.maintab").tabs({
        // the code for this event prevents the tabs from always reloading their content everytime 
        // the they're clicked on -- so content for each tab is loaded only once on first click
        beforeLoad: function (event, ui) {
            if ($(ui.tab).data("loaded")) {
                event.preventDefault();
                return;
            } else {
                // this tab is loading...show wait indicator in tab
                //$(ui.tab).addClass("showWaiting");
            }
            ui.jqXHR.success(function () {
                $(ui.tab).data("loaded", true);
            });
        },
        load: function (event, ui) {
            // done loading, remove wait indicator from tab
            //$(ui.tab).removeClass("showWaiting");
        },
        //show: { effect: "fade", duration: 500 },
        activate: function (event, ui) {
            // new tab has been activated and it's panel now visible
            // trigger our custom event for notifying of visibility change
            $("body").trigger("electionsVisibilityChanged");
        },
        beforeActivate: function (event, ui) {
            var index = ui.newTab.index();
            if (index == 0) {
                return $("body").trigger("RefreshSummary");//, [ui.oldPanel, ui.newPanel]);
            }
           
            //if ($(ui.newTab).attr("data-help-key") == "PlatsAdminHelpLink") {
            //    startHelp();
            //    // help link is not actually a tab, so we cancel activation
            //    return false;
            //} else {
			//	return $("body").triggerHandler("ElectionsAdminPageChange", [ui.oldPanel, ui.newPanel]);
            //}
        }
    });

    // need to setup custom event to be triggered when all window resize events
    // have completed -- prevents nasty recursion issues in IE
    $(window).on('resize', function () {
        if (this.resizeTO) clearTimeout(this.resizeTO);
        this.resizeTO = setTimeout(function () {
            $(this).trigger('resizeEnd');
        }, 500);
    });


	
});

var COLFireConference = {};
COLFireConference.ConferenceYear = '2018';
COLFireConference.StartDate = '04/19/2018';

function numberWithCommas(x) {
    return x.toString().replace(/\B(?=(\d{3})+(?!\d))/g, ",");
}



var config = {
    base: ""
};

Number.prototype.formatMoney = function (c, d, t) {
    var n = this,
        c = isNaN(c = Math.abs(c)) ? 2 : c,
        d = d == undefined ? "." : d,
        t = t == undefined ? "," : t,
        s = n < 0 ? "-" : "",
        i = parseInt(n = Math.abs(+n || 0).toFixed(c)) + "",
        j = (j = i.length) > 3 ? j % 3 : 0;
    return s + (j ? i.substr(0, j) + t : "") + i.substr(j).replace(/(\d{3})(?=\d)/g, "$1" + t) + (c ? d + Math.abs(n - i).toFixed(c).slice(2) : "");
};

String.prototype.isEmail = function () {
    var regex = /^([a-zA-Z0-9_.+-])+\@(([a-zA-Z0-9-])+\.)+([a-zA-Z0-9]{2,4})+$/;
    return regex.test(this);
}


String.prototype.isDate = function () {
    var regex = /([0-9][1-2])\/([0-2][0-9]|[3][0-1])\/((19|20)[0-9]{2})/;
    return regex.test(this);
}

String.prototype.isTime = function () {
    var regex = /^(0?[1-9]|1[012])(:[0-5]\d) [APap][mM]$/;
    return regex.test(this);
}

String.prototype.isSSN = function () {
    var regex = /^\d{4}$/;
    return regex.test(this);
}

String.prototype.isPhone = function () {
    var regex = /^(\+0?1\s)?\(?\d{3}\)?[\s.-]\d{3}[\s.-]\d{4}$/;
    return regex.test(this);
}

String.prototype.isZIP = function () {
    var regex = /^\d{5}(?:[-\s]\d{4})?$/;
    return regex.test(this);
}

String.prototype.toDate = function () {
    var parts = this.split('/');
    return new Date(parts[2], parts[0]-1, parts[1]);
}


// Simulates PHP's date function
Date.prototype.format = function(format) {
    var returnStr = '';
    var replace = Date.replaceChars;
    for (var i = 0; i < format.length; i++) {       var curChar = format.charAt(i);         if (i - 1 >= 0 && format.charAt(i - 1) == "\\") {
            returnStr += curChar;
        }
        else if (replace[curChar]) {
            returnStr += replace[curChar].call(this);
        } else if (curChar != "\\"){
            returnStr += curChar;
        }
    }
    return returnStr;
};

Date.replaceChars = {
    shortMonths: ['Jan', 'Feb', 'Mar', 'Apr', 'May', 'Jun', 'Jul', 'Aug', 'Sep', 'Oct', 'Nov', 'Dec'],
    longMonths: ['January', 'February', 'March', 'April', 'May', 'June', 'July', 'August', 'September', 'October', 'November', 'December'],
    shortDays: ['Sun', 'Mon', 'Tue', 'Wed', 'Thu', 'Fri', 'Sat'],
    longDays: ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday'],

    // Day
    d: function() { return (this.getDate() < 10 ? '0' : '') + this.getDate(); },
    D: function() { return Date.replaceChars.shortDays[this.getDay()]; },
    j: function() { return this.getDate(); },
    l: function() { return Date.replaceChars.longDays[this.getDay()]; },
    N: function() { return this.getDay() + 1; },
    S: function() { return (this.getDate() % 10 == 1 && this.getDate() != 11 ? 'st' : (this.getDate() % 10 == 2 && this.getDate() != 12 ? 'nd' : (this.getDate() % 10 == 3 && this.getDate() != 13 ? 'rd' : 'th'))); },
    w: function() { return this.getDay(); },
    z: function() { var d = new Date(this.getFullYear(),0,1); return Math.ceil((this - d) / 86400000); }, // Fixed now
    // Week
    W: function() { var d = new Date(this.getFullYear(), 0, 1); return Math.ceil((((this - d) / 86400000) + d.getDay() + 1) / 7); }, // Fixed now
    // Month
    F: function() { return Date.replaceChars.longMonths[this.getMonth()]; },
    m: function() { return (this.getMonth() < 9 ? '0' : '') + (this.getMonth() + 1); },
    M: function() { return Date.replaceChars.shortMonths[this.getMonth()]; },
    n: function() { return this.getMonth() + 1; },
    t: function() { var d = new Date(); return new Date(d.getFullYear(), d.getMonth(), 0).getDate() }, // Fixed now, gets #days of date
    // Year
    L: function() { var year = this.getFullYear(); return (year % 400 == 0 || (year % 100 != 0 && year % 4 == 0)); },   // Fixed now
    o: function() { var d  = new Date(this.valueOf());  d.setDate(d.getDate() - ((this.getDay() + 6) % 7) + 3); return d.getFullYear();}, //Fixed now
    Y: function() { return this.getFullYear(); },
    y: function() { return ('' + this.getFullYear()).substr(2); },
    // Time
    a: function() { return this.getHours() < 12 ? 'am' : 'pm'; },
    A: function() { return this.getHours() < 12 ? 'AM' : 'PM'; },
    B: function() { return Math.floor((((this.getUTCHours() + 1) % 24) + this.getUTCMinutes() / 60 + this.getUTCSeconds() / 3600) * 1000 / 24); }, // Fixed now
    g: function() { return this.getHours() % 12 || 12; },
    G: function() { return this.getHours(); },
    h: function() { return ((this.getHours() % 12 || 12) < 10 ? '0' : '') + (this.getHours() % 12 || 12); },
    H: function() { return (this.getHours() < 10 ? '0' : '') + this.getHours(); },
    i: function() { return (this.getMinutes() < 10 ? '0' : '') + this.getMinutes(); },
    s: function() { return (this.getSeconds() < 10 ? '0' : '') + this.getSeconds(); },
    u: function() { var m = this.getMilliseconds(); return (m < 10 ? '00' : (m < 100 ? '0' : '')) + m; },
    // Timezone
    e: function() { return "Not Yet Supported"; },
    I: function() {
        var DST = null;
            for (var i = 0; i < 12; ++i) {
                    var d = new Date(this.getFullYear(), i, 1);
                    var offset = d.getTimezoneOffset();

                    if (DST === null) DST = offset;
                    else if (offset < DST) { DST = offset; break; }                     else if (offset > DST) break;
            }
            return (this.getTimezoneOffset() == DST) | 0;
        },
    O: function() { return (-this.getTimezoneOffset() < 0 ? '-' : '+') + (Math.abs(this.getTimezoneOffset() / 60) < 10 ? '0' : '') + (Math.abs(this.getTimezoneOffset() / 60)) + '00'; },
    P: function() { return (-this.getTimezoneOffset() < 0 ? '-' : '+') + (Math.abs(this.getTimezoneOffset() / 60) < 10 ? '0' : '') + (Math.abs(this.getTimezoneOffset() / 60)) + ':00'; }, // Fixed now
    T: function() { var m = this.getMonth(); this.setMonth(0); var result = this.toTimeString().replace(/^.+ \(?([^\)]+)\)?$/, '$1'); this.setMonth(m); return result;},
    Z: function() { return -this.getTimezoneOffset() * 60; },
    // Full Date/Time
    c: function() { return this.format("Y-m-d\\TH:i:sP"); }, // Fixed now
    r: function() { return this.toString(); },
    U: function() { return this.getTime() / 1000; }
};

var createDTTTButton = function (name, action) {
	 TableTools.BUTTONS[name] = {
		"sAction": "text",
		"sTag": "default",
		"sFieldBoundary": "",
		"sFieldSeperator": "\t",
		"sNewLine": "<br>",
		"sToolTip": "",
		"sButtonClass": "DTTT_button_text",
		"sButtonClassHover": "DTTT_button_text_hover",
		"sButtonText": "Download",
		"mColumns": "all",
		"bHeader": true,
		"bFooter": true,
		"sDiv": "",
		"fnMouseover": null,
		"fnMouseout": null,
		"fnClick": action,
		"fnSelect": null,
		"fnComplete": null,
		"fnInit": null
	};	
}

var jqDialog = function (dialogWidth, dialogHeight, dialogDoneButtonTitle, dialogTitle, snippetSource, dialogContainer, evtRefresh) {

    // need to create div to hold dialog -- if not already existing
    if (jQuery("#" + dialogContainer).length == 0) {
        jQuery("body").append("<div style='display:none;' title='" + dialogTitle + "' id='" + dialogContainer + "' />");
    } else {
        // div is there already...just need to update the title
        jQuery("#" + dialogContainer).attr("title", dialogTitle);
    }
    dialogContainer = "#" + dialogContainer;

    // create button array
    var dba = [
        {
            "text": "Cancel",
            "click": function () {
                jQuery(dialogContainer).dialog("close");
            }
        }
    ];

    // call back function after form is updated on server
    var subUpdateCallBack = function (status, err) {
        if (status != "0") {  // fail 
           // Notifier.error(err, "Submit Failed");
        } else {
            jQuery(".fc-form-notice-container").trigger(evtRefresh);

            jQuery(dialogContainer).dialog("close");
        }
    };

    // user defined button
    if (dialogDoneButtonTitle) {
        var db = {};
        db.text = dialogDoneButtonTitle;
        db.click = function () {

            // trigger handler to notify all listeners that we are done
            jQuery(".fc-form-notice-container").trigger("fcformnoticeupdateevent", [subUpdateCallBack]);
        }
        dba.push(db);
    }

    // dialog definition
    var jqDialogMain = {
        buttons: dba,
        resizable: false,
        autoOpen: true,
        modal: true,
        height: dialogHeight,
        width: dialogWidth,
        close: function () {
            jQuery(dialogContainer).dialog("destroy");
            jQuery(dialogContainer).html("");
        },
        open: function (event, ui) {
        }
    }

    // finally create the dialog
    jQuery(dialogContainer).dialog(jqDialogMain);

    // hack that allows inputs that appear outside of a visible jquery ui dialog to have focus
    jQuery.ui.dialog.prototype._allowInteraction = function (e) {
        return !!$(e.target).closest('.ui-dialog, .ui-datepicker, .DTED_Lightbox_Content').length;
    };

    // showing Loading message while source is being retrieved
    jQuery(dialogContainer).html("<p style='margin-top:100px;height:300px;text-align:center;font-weight:bold;'>Loading...<p>");
    // need to add random number to snippet source query string so browsers don't try to pull from cache
    // however, dont' do this if incoming url already has a querystring
    var d = new Date(); var msd = "";
    if (snippetSource.indexOf("?") == -1)
        msd = "?z=" + d.getMilliseconds() * d.getSeconds() + d.getMinutes();
    // get the source and inject into dialog
    jQuery.get(snippetSource + msd, function (data) {
        $(dialogContainer).scrollTop(0);
        jQuery(dialogContainer).html(data);
        // dialog should now be open...make sure it's scrolled to top
        //setTimeout(function () {
        jQuery(dialogContainer).animate({ scrollTop: 0 });
        //}, 0);
    });
};


var jqDialogPop = function (dialogWidth, dialogHeight, dialogDoneButtonTitle, dialogTitle, snippetSource, dialogContainer) {

    // need to create div to hold dialog -- if not already existing
    if (jQuery("#" + dialogContainer).length == 0) {
        jQuery("body").append("<div style='display:none;' title='" + dialogTitle + "' id='" + dialogContainer + "' />");
    } else {
        // div is there already...just need to update the title
        jQuery("#" + dialogContainer).attr("title", dialogTitle);
    }
    dialogContainer = "#" + dialogContainer;

    // dialog definition
    var jqDialogMain = {
        resizable: false,
        autoOpen: true,
        modal: true,
        height: dialogHeight,
        width: dialogWidth,
        close: function () {
            jQuery(dialogContainer).dialog("destroy");
            jQuery(dialogContainer).html("");
        }
    }

    // finally create the dialog
    jQuery(dialogContainer).dialog(jqDialogMain);

    // hack that allows inputs that appear outside of a visible jquery ui dialog to have focus
    $.ui.dialog.prototype._allowInteraction = function (e) {
        return !!$(e.target).closest('.ui-dialog, .ui-datepicker, .DTED_Lightbox_Content').length;
    };

    // showing Loading message while source is being retrieved
    jQuery(dialogContainer).html("<p style='margin-top:100px;height:300px;text-align:center;font-weight:bold;'>Loading...<p>");
    // need to add random number to snippet source query string so browsers don't try to pull from cache
    // however, dont' do this if incoming url already has a querystring
    var d = new Date(); var msd = "";
    if (snippetSource.indexOf("?") == -1)
        msd = "?z=" + d.getMilliseconds() * d.getSeconds() + d.getMinutes();
    // get the source and inject into dialog
    jQuery.get(snippetSource + msd, function (data) {
        jQuery(dialogContainer).html(data);
    });


    
};

var jqDialog1 = function (dialogWidth, dialogHeight, dialogDoneButtonTitle, dialogTitle, snippetSource, dialogContainer, printFile) {

    // need to create div to hold dialog -- if not already existing
    if (jQuery("#" + dialogContainer).length == 0) {
        jQuery("body").append("<div style='display:none;' title='" + dialogTitle + "' id='" + dialogContainer + "' />");
    } else {
        // div is there already...just need to update the title
        jQuery("#" + dialogContainer).attr("title", dialogTitle);
    }
    dialogContainer = "#" + dialogContainer;

    // create button array
    var dba = [
        {
            "text": "Exit",
            "click": function () {
                jQuery(dialogContainer).dialog("close");
            }
        }
    ];

    // call back function after form is updated on server
    var subUpdateCallBack = function (status, err) {

        if (status != "0") {  // fail 
           // Notifier.error(err, "Submit Failed");
        } else {
            jQuery(".bss-form-notice-container").trigger("bsseformnoticedialogclosed");
            jQuery(dialogContainer).dialog("close");
        }
    };

    // user defined button
    if (dialogDoneButtonTitle) {
        var db = {};
        db.text = dialogDoneButtonTitle;
        db.click = function () {

            // trigger handler to notify all listeners that we are done
            jQuery(".bss-form-notice-container").trigger("bsseformnoticeupdateevent", [subUpdateCallBack]);
        }
        dba.push(db);
    }

    var printContainer = function () {
        //$(".bss-form-notice-container").printElement(
        //    {
        //        printMode: 'popup',
        //        pageTitle: dialogTitle,
        //        leaveOpen: false,
        //        overrideElementCSS: [
        //            {
        //                href: '/Assets/css/formprint.css',
        //                media: 'print'
        //            }
        //        ]
        //    }
        //);
        
        var windowUrl = 'about:blank';
        var uniqueName = new Date();
        var windowName = 'Print No SSN' + uniqueName.getTime();
        var myPrintContent = document.getElementById('divReport');
        var myPrintWindow = window.open(windowUrl, windowName, 'left=300,top=100,width=400,height=400');
        myPrintWindow.document.write(myPrintContent.innerHTML);
        //myPrintWindow.document.getElementById('hidden_div').style.display = 'none';
        myPrintWindow.document.close();
        myPrintWindow.focus();
        myPrintWindow.print();
        myPrintWindow.close();
    };

    // dialog definition
    var jqDialogMain = {
        buttons: dba,
        resizable: false,
        autoOpen: true,
        modal: true,
        height: dialogHeight,
        width: dialogWidth,
        close: function () {
            jQuery(dialogContainer).dialog("destroy");
            jQuery(dialogContainer).html("");
        },
        open: function (event, ui) {
            if (printFile && printFile.length > 0) {
                $("<a style='margin-top: 8px;' href='" + printFile + "' target='_blank'>Print Form</a>").appendTo(".ui-dialog-buttonpane").button();
                //$(".ui-dialog-buttonpane").append("<a style='text-decoration:underline;color:blue;' href='" + printFile + "' target='_blank'>Print Form</a> (optional)");
            } else {
                $("<a style='margin-top: 8px;'>Print</a>").appendTo(".ui-dialog-buttonpane").button().on("click", function () { printContainer(); });
            }
        }
    }

    // finally create the dialog
    jQuery(dialogContainer).dialog(jqDialogMain);

    // hack that allows inputs that appear outside of a visible jquery ui dialog to have focus
    jQuery.ui.dialog.prototype._allowInteraction = function (e) {
        return !!$(e.target).closest('.ui-dialog, .ui-datepicker, .DTED_Lightbox_Content').length;
    };

    // showing Loading message while source is being retrieved
    jQuery(dialogContainer).html("<p style='margin-top:100px;height:300px;text-align:center;font-weight:bold;'>Loading...<p>");
    // need to add random number to snippet source query string so browsers don't try to pull from cache
    // however, dont' do this if incoming url already has a querystring
    var d = new Date(); var msd = "";
    if (snippetSource.indexOf("?") == -1)
        msd = "?z=" + d.getMilliseconds() * d.getSeconds() + d.getMinutes();
    // get the source and inject into dialog
    jQuery.get(snippetSource + msd, function (data) {
        $(dialogContainer).scrollTop(0);
        jQuery(dialogContainer).html(data);
        // dialog should now be open...make sure it's scrolled to top
        //setTimeout(function () {
        jQuery(dialogContainer).animate({ scrollTop: 0 });
        //}, 0);
    });
};
```

<script></script>