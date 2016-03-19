brew update
install perlbrew
perlbrew install perl-5.22.1
perlbrew switch perl-5.22.1
perlbrew install-cpanm

cpanm Path::Class
cpanm rlib
cpanm File::BOM

cpanm LWP::Simple
cpanm HTTP::Tiny
cpanm Task::Biodiverse::NoGUI
cpanm Task::Biodiverse
cpanm Gnome2::Canvas
brew install gtkmm
brew install libgnomecanvas


Install macport
cpanm Geo::GDAL
export PERL_GDAL_NO_VERSION_CHECK=1
export PERL_GDAL_CONFIG=/opt/local/bin/gdal-config

GMO_IGNORE_UNIMPLEMENTED   0x0002