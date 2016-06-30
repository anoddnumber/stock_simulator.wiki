I wrote this and thought it was cool but ended up not using it

    removeIdOfChildren($(this.target));

    var children = $(this.target).children();
    for (var i = 0; i < children.length; i++) {
        $(children[i]).attr("class", "oldChildren");
    }

    $(this.target).append('<div id="temp"></div>');
    $('#temp').hide();
    $('#temp').html(simulator.get(0));

    //instead of page.init here, we put the inits in each of the js files and use
    //jquery.getScript() here to load and execute the desired js file
    if (script) {
        $.getScript(script, function() {
            $('.oldChildren').remove();
            var contents = $("#temp").contents();
            $("#temp").replaceWith(contents);
        });
    }