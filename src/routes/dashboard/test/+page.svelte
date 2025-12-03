<script lang="ts">
  // Interesting observation:
  // When experimental async flag is enabled,
  // On a clean load of `/dashboard`
  // this will log on link hover
  // When flag is disabled, it won't
  console.log('Dashboard test page loaded');
</script>

<p>
  Dashboard test
</p>

<p>
When experimental async flag is enabled, this page does not load
when navigating from `/start` to `/dashboard` to `/dashboard/test`.
</p>


