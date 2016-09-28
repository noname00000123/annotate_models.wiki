``   
   # Example annotate a single file from console

   require 'annotate'

   options = {
     :is_rake=>true,
     :position=>"before",
     :position_in_class=>"before",
     :position_in_fixture=>"after",
     :position_in_factory=>"before",
     :position_in_test=>"before",
     :position_in_serializer=>"before",
     :show_foreign_keys=>true,
     :show_indexes=>true,
     :simple_indexes=>false,
     :model_dir=>["../piktur_core/app/models"],
     :root_dir=>[],
     :include_version=>true,
     :require=>[],
     :exclude_tests=>true,
     :exclude_factories=>true,
     :exclude_fixtures=>true,
     :exclude_serializers=>true,
     :exclude_scaffolds=>true,
     :exclude_controllers=>true,
     :exclude_helpers=>true,
     :exclude_sti_subclasses=>false,
     :ignore_model_sub_dir=>false,
     :format_bare=>false,
     :format_rdoc=>false,
     :format_markdown=>true,
     :sort=>true,
     :force=>false,
     :classified_sort=>false,
     :trace=>false,
     :wrapper_open=>"@schema",
     :wrapper_close=>"@!schema",
     :ignore_columns=>nil,
     :ignore_routes=>nil,
     :hide_limit_column_types=>"<%= AnnotateModels::NO_LIMIT_COL_TYPES.join(\",\") %>"
   }

   AnnotateModels.annotate(
      Catalogue::Item::Artwork, 
      Piktur::Engine.root.join('app/models/catalogue/item/artwork.rb').to_s, 
      "## Schema Information\n# Schema version: 20160820033929", 
      options
   )
``