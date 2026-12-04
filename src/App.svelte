<script lang="ts">
 import { Button, Input, Field, FieldLabel, FieldDescription, FieldError, Checkbox, Select, SelectTrigger, SelectValue, SelectContent, SelectItem, Dialog, DialogTrigger, DialogBackdrop, DialogContent, DialogTitle, DialogDescription, DialogClose, Separator, Badge, Table, TableCaption, TableHeader, TableBody, TableRow, TableHead, TableCell, Card, CardHeader, CardContent, CardFooter, Alert, AlertTitle, AlertDescription, Progress, Spinner, Textarea, RadioGroup, Radio, Switch, Slider, SliderControl, SliderTrack, SliderIndicator, SliderThumb, SliderValue, Tabs, TabsList, TabsTab, TabsPanel, Menu, MenuTrigger, MenuContent, MenuItem, Popover, PopoverTrigger, PopoverContent, PopoverTitle, PopoverDescription, PopoverClose, Tooltip, TooltipTrigger, TooltipContent } from './lib';
 type Settings = { name: string; access: string; notifications: boolean };
 let saved = $state<Settings>({name:'Default workspace',access:'private',notifications:true});
 let draftName = $state('Default workspace');
 let draftAccess = $state<string|null>('private');
 let draftNotifications = $state<boolean|'indeterminate'>(true);
 let modalName = $state('Default workspace');
 let modalAccess = $state<string|null>('private');
 let dialogOpen = $state(false);
 let hasSaved = $state(false);
 let formVersion = $state(0);
 let showActivityDetails = $state(false);
 let checkRunning = $state(false);
 let checkMessage = $state('Ready to check.');
 let checkError = $state('');
 let completedSteps = $state(2);
 let navTab = $state<string|null>('overview');
 let navAction = $state('No action selected.');
 let navNote = $state('Local note');
 let controlsNotice = $state('No preferences submitted.');
 let preferences = $state({description:'Local workspace',mode:'standard',autosave:true,density:40});
 let preferenceVersion = $state(0);
 function resetPreferences(event: Event) { event.preventDefault(); preferenceVersion += 1; }
 const catalog = [
  {title:'Controls and input', items:[['Button','#pilot-states'],['Input','#pilot-states'],['Textarea','#control-states'],['Checkbox','#pilot-states'],['Radio Group','#control-states'],['Switch','#control-states'],['Select','#pilot-states'],['Slider','#control-states'],['Field','#pilot-states']]},
  {title:'Navigation',items:[['Tabs','#navigation-title'],['Dropdown Menu','#navigation-title']]},
  {title:'Overlays',items:[['Dialog','#settings-title'],['Popover','#navigation-title'],['Tooltip','#navigation-title']]},
  {title:'Information display',items:[['Typography','#information-title'],['Separator','#information-title'],['Badge','#information-title'],['Table','#information-title'],['Card','#information-title']]},
  {title:'Feedback',items:[['Alert','#feedback-title'],['Progress','#feedback-title'],['Spinner','#feedback-title']]}
 ];
 function submitPreferences(event: SubmitEvent) { event.preventDefault(); const data = new FormData(event.currentTarget as HTMLFormElement); preferences = {description:String(data.get('description') ?? ''),mode:String(data.get('mode') ?? ''),autosave:data.has('autosave'),density:Number(data.get('density') ?? 0)}; controlsNotice = JSON.stringify(Object.fromEntries(data)); }
 function startCheck() { completedSteps = 0; checkRunning = true; checkMessage = 'Checking workspace…'; checkError = ''; }
 function completeCheck() { completedSteps = 4; checkRunning = false; checkMessage = 'Check completed successfully.'; }
 function failCheck() { checkRunning = false; checkMessage = 'Check stopped.'; checkError = 'Check failed. Try again.'; }
 const choices = [{value:'private',label:'Private'},{value:'team',label:'Team'},{value:'public',label:'Public'},{value:'restricted',label:'Restricted (unavailable)',disabled:true}];
 const notice = $derived(hasSaved ? 'Saved: ' + saved.name + ' · ' + saved.access + ' · notifications: ' + (saved.notifications ? 'on' : 'off') : 'No changes saved.');
 function save(event: SubmitEvent) {
   event.preventDefault();
   const data = new FormData(event.currentTarget as HTMLFormElement);
   saved = {name:String(data.get('workspace') ?? ''),access:String(data.get('access') ?? ''),notifications:data.has('notifications')};
   hasSaved = true;
 }
 function reset(event: Event) {
   event.preventDefault();
   draftName = saved.name;
   draftAccess = saved.access;
   draftNotifications = saved.notifications;
   // Recreate only form controls to clear SDK validation state; keep Reset focused.
   formVersion += 1;
 }
 function prepareDialog(open: boolean) {
   if (open) { modalName = saved.name; modalAccess = saved.access; }
 }
 function apply(event: SubmitEvent) {
   event.preventDefault();
   const data = new FormData(event.currentTarget as HTMLFormElement);
   saved = {...saved,name:String(data.get('workspace') ?? ''),access:String(data.get('access') ?? '')};
   draftName = saved.name;
   draftAccess = saved.access;
   hasSaved = true;
   formVersion += 1;
   dialogOpen = false;
 }
</script>
{#snippet accessOptions()}
 <SelectTrigger><SelectValue placeholder="Choose access" /></SelectTrigger>
 <SelectContent>{#each choices as choice (choice.value)}<SelectItem value={choice.value} disabled={choice.disabled}>{choice.label}</SelectItem>{/each}</SelectContent>
{/snippet}
{#snippet accessField(name: string, initial: string)}
 <Field {name}>
  <FieldLabel>Access level</FieldLabel>
  <Select defaultValue={initial} required>
   {@render accessOptions()}
  </Select>
  <FieldError match="valueMissing">Choose an access level.</FieldError>
 </Field>
{/snippet}
<main class="ui-typography">
 <header class="mast"><span>UI COMPONENTS / CATALOG</span><span>22 / 22</span></header>
 <h1>Workspace console</h1>
 <p class="intro">Native HTML + UI SDK · Complete experimental component library</p>
 <nav class="page-nav" aria-label="Demo sections"><a href="#workspace-title">Workspace</a><a href="#catalog-title">Component catalog</a><a href="#feedback-title">Feedback</a></nav>
 <h2 id="workspace-title" class="section-heading">Workspace</h2>
 <p class="intro">Edit local settings, review preferences and run a simulated check. Changes are kept in memory; no external services are connected.</p>
 <div class="workspace-grid">
 <section class="panel" aria-labelledby="settings-title">
  <h3 id="settings-title" class="section-heading">Workspace settings</h3>
  <form onsubmit={save} onreset={reset} class="stack">
   {#key formVersion}
   <Field name="workspace"><FieldLabel>Workspace name</FieldLabel><Input bind:value={draftName} required/><FieldDescription>Displayed to all workspace members.</FieldDescription><FieldError match="valueMissing">Enter a workspace name.</FieldError></Field>
   <Field name="access"><FieldLabel>Access level</FieldLabel><Select bind:value={draftAccess} required>{@render accessOptions()}</Select><FieldError match="valueMissing">Choose an access level.</FieldError></Field>
   <label class="checkline"><Checkbox name="notifications" value="yes" bind:checked={draftNotifications}/> Enable notifications</label>
   {/key}
   <div class="actions"><Button type="reset">Reset</Button><Button type="submit" variant="primary">Save changes</Button></div>
   <p class="status" role="status">{notice}</p>
  </form>
  <div class="dialog-row">
   <Dialog bind:open={dialogOpen} onOpenChange={prepareDialog}>
    <DialogTrigger id="edit-trigger">Edit in dialog</DialogTrigger><DialogBackdrop/>
    <DialogContent>
     <DialogTitle>Edit workspace</DialogTitle><DialogDescription>Change the workspace name and access level in a modal.</DialogDescription>
     <form class="stack" onsubmit={apply}>
      <Field name="workspace"><FieldLabel>Workspace name</FieldLabel><Input bind:value={modalName} required/><FieldError match="valueMissing">Enter a name.</FieldError></Field>
      <Field name="access"><FieldLabel>Access level</FieldLabel><Select bind:value={modalAccess} required>{@render accessOptions()}</Select><FieldError match="valueMissing">Choose an access level.</FieldError></Field>
      <div class="actions"><DialogClose>Cancel</DialogClose><Button type="submit" variant="primary">Apply</Button></div>
     </form>
    </DialogContent>
   </Dialog>
  </div>
 </section>
 <section class="control-samples" aria-labelledby="controls-title">
  <h3 id="controls-title">Preferences</h3>
  <Card>
   <CardHeader><h4>Workspace preferences</h4><p class="ui-text-muted">Local form with SDK controls.</p></CardHeader>
   <CardContent>
    <form id="preferences-form" class="stack" onsubmit={submitPreferences} onreset={resetPreferences}>
     {#key preferenceVersion}
     <Field name="description"><FieldLabel>Workspace description</FieldLabel><Textarea defaultValue={preferences.description} rows={3} required/><FieldDescription>Describe the purpose of this workspace.</FieldDescription><FieldError match="valueMissing">Enter a description.</FieldError></Field>
     <Field name="mode"><FieldLabel>Working mode</FieldLabel><RadioGroup defaultValue={preferences.mode} required>
      <label class="checkline"><Radio value="standard"/> Standard</label>
      <label class="checkline"><Radio value="quiet"/> Quiet</label>
      <label class="checkline"><Radio value="restricted" disabled/> Restricted (unavailable)</label>
     </RadioGroup><FieldError match="valueMissing">Choose a working mode.</FieldError></Field>
     <label class="checkline"><Switch name="autosave" value="yes" defaultChecked={preferences.autosave}/> Auto-save</label>
     <Field name="density"><FieldLabel>Density</FieldLabel><Slider defaultValue={preferences.density} min={0} max={100} step={10}>
      <SliderControl><SliderTrack><SliderIndicator/><SliderThumb/></SliderTrack></SliderControl><SliderValue/>
     </Slider><FieldDescription>Adjust the workspace density in steps of 10.</FieldDescription></Field>
     {/key}
     <div class="actions"><Button type="reset">Reset preferences</Button><Button type="submit" variant="primary">Save preferences</Button></div>
     <p id="preferences-result" class="status" role="status">{controlsNotice}</p>
    </form>
   </CardContent>
  </Card>
  </section>
 </div>
 <section class="navigation-samples" aria-labelledby="navigation-title">
  <h3 id="navigation-title">Navigation and overlays</h3>
  <Card>
   <CardHeader><h4>Workspace tools</h4><p class="ui-text-muted">Navigation, actions and contextual information.</p></CardHeader>
   <CardContent>
    <Tabs bind:value={navTab}>
     <TabsList aria-label="Workspace views"><TabsTab value="overview">Overview</TabsTab><TabsTab value="activity">Activity</TabsTab><TabsTab value="archive" disabled>Archive</TabsTab></TabsList>
     <TabsPanel value="overview"><dl class="summary-data"><dt>Workspace</dt><dd id="current-workspace">{saved.name}</dd><dt>Access</dt><dd>{saved.access}</dd><dt>Notifications</dt><dd>{saved.notifications ? "On" : "Off"}</dd><dt>Description</dt><dd>{preferences.description}</dd><dt>Mode</dt><dd id="current-mode">{preferences.mode}</dd><dt>Auto-save</dt><dd>{preferences.autosave ? "On" : "Off"}</dd><dt>Density</dt><dd class="ui-text-numeric">{preferences.density}</dd></dl></TabsPanel>
     <TabsPanel value="activity"><div class="feedback-stack"><p class="compact">Activity: recent changes and actions.</p><Badge variant={checkError ? "danger" : checkRunning ? "warning" : completedSteps === 4 ? "success" : "neutral"}>{checkError ? "Failed" : checkRunning ? "Running" : completedSteps === 4 ? "Complete" : "Ready"}</Badge><p class="compact">{checkMessage}</p><Progress aria-label="Check progress" max={4} value={completedSteps}/><a href="#loading-example">Check controls</a></div></TabsPanel>
     <TabsPanel value="archive"><p>Archive is unavailable.</p></TabsPanel>
    </Tabs>
    <div class="nav-tools">
     <Menu presentation="popover">
      <MenuTrigger id="nav-menu">Actions</MenuTrigger>
      <MenuContent align="start" sideOffset={4}>
       <MenuItem onSelect={()=>{navAction='Overview refreshed'; navTab='overview';}}>Refresh</MenuItem>
       <MenuItem onSelect={()=>{navTab='activity';navAction='Activity selected';}}>View activity</MenuItem>
       <MenuItem disabled>Archive workspace</MenuItem>
      </MenuContent>
     </Menu>
     <Popover presentation="popover">
      <PopoverTrigger id="nav-popover">Note</PopoverTrigger>
      <PopoverContent align="start" sideOffset={4}>
       <PopoverTitle>Workspace note</PopoverTitle><PopoverDescription>Edit a local note or choose a preset.</PopoverDescription>
       <div class="feedback-stack">
        <Field><FieldLabel>Note text</FieldLabel><Input bind:value={navNote}/></Field>
        <Menu presentation="popover"><MenuTrigger id="nav-nested-menu">Presets</MenuTrigger><MenuContent align="start" sideOffset={4}><MenuItem onSelect={()=>{navNote='Review pending';}}>Review pending</MenuItem><MenuItem onSelect={()=>{navNote='Ready';}}>Ready</MenuItem></MenuContent></Menu>
        <PopoverClose>Done</PopoverClose>
       </div>
      </PopoverContent>
     </Popover>
     <Tooltip type="description" delay={250}><TooltipTrigger id="nav-tooltip" onclick={()=>{navTab='overview';navAction='View reset';}}>Reset view</TooltipTrigger><TooltipContent sideOffset={4}>Return to the overview tab.</TooltipContent></Tooltip>
    </div>
    <p id="nav-action" class="status" role="status">{navAction}</p>
    <p class="ui-text-small compact">Note: {navNote}</p>
   </CardContent>
  </Card>
 </section>
 <Separator decorative style="margin-block:var(--ui-space-6)"/>
 <h2 id="catalog-title" class="section-heading">Component catalog</h2>
 <p class="intro">22 components · 13 UI SDK · 9 native HTML/CSS. Open the examples to inspect their states; navigation and overlays are also demonstrated in the workspace above.</p>
 <nav class="catalog-index" aria-label="Component index">
  {#each catalog as group}
   <div><h3>{group.title}</h3><ul>{#each group.items as item}<li><a href={item[1]}>{item[0]}</a></li>{/each}</ul></div>
  {/each}
 </nav>
 <section class="samples" aria-labelledby="pilot-states">
  <h3 id="pilot-states">Button, Input, Field, Checkbox and Select states</h3>
  <div class="sample-grid">
   <div class="stack sample-stack">
    <h4>Button</h4><div class="buttons"><Button variant="primary">Primary</Button><Button>Secondary</Button><Button disabled>Disabled</Button></div>
    <h4>Checkbox</h4>
    <label class="checkline"><Checkbox defaultChecked={false}/> Unchecked</label>
    <label class="checkline"><Checkbox defaultChecked/> Checked</label>
    <label class="checkline"><Checkbox defaultChecked="indeterminate"/> Mixed</label>
    <label class="checkline"><Checkbox defaultChecked disabled/> Disabled checked</label>
   </div>
   <div class="stack sample-stack">
    <h4>Input / Field</h4>
    <Field invalid><FieldLabel>Invalid field</FieldLabel><Input placeholder="Required"/><FieldError match>Enter a value.</FieldError></Field>
    <Field><FieldLabel>Read only</FieldLabel><Input defaultValue="Read only" readonly/></Field>
    <Field disabled><FieldLabel>Disabled</FieldLabel><Input defaultValue="Disabled"/></Field>
    <h4>Select</h4>{@render accessField('sample-access','team')}
    <Field disabled><FieldLabel>Disabled select</FieldLabel><Select defaultValue="private"><SelectTrigger><SelectValue/></SelectTrigger><SelectContent><SelectItem value="private">Private</SelectItem></SelectContent></Select></Field>
   </div>
  </div>
 </section>
 <section class="control-samples" aria-labelledby="control-states"><h3 id="control-states">Additional control states</h3><div class="sample-grid">
   <div class="stack sample-stack">
    <h4>Textarea</h4>
    <Field invalid><FieldLabel>Invalid description</FieldLabel><Textarea placeholder="Required"/><FieldError match>Enter a description.</FieldError></Field>
    <Field><FieldLabel>Read-only description</FieldLabel><Textarea defaultValue="Read only" readOnly/></Field>
    <Field disabled><FieldLabel>Disabled description</FieldLabel><Textarea defaultValue="Disabled"/></Field>
   </div>
   <div class="stack sample-stack">
    <h4>Radio Group / Switch</h4>
    <RadioGroup aria-label="Disabled choice" defaultValue="selected" disabled><label class="checkline"><Radio value="selected"/> Disabled selected</label><label class="checkline"><Radio value="other"/> Disabled unselected</label></RadioGroup>
    <label class="checkline"><Switch defaultChecked={false}/> Off</label>
    <label class="checkline"><Switch defaultChecked disabled/> Disabled on</label>
    <label class="checkline"><Switch disabled/> Disabled off</label>
    <h4>Slider</h4>
    <Slider defaultValue={70} disabled><SliderControl><SliderTrack><SliderIndicator/><SliderThumb aria-label="Disabled density"/></SliderTrack></SliderControl><SliderValue/></Slider>
   </div>
  </div>
 </section>
 <section class="information-samples" aria-labelledby="information-title">
  <h3 id="information-title">Information display</h3>
  <Card id="summary-card" role="region" aria-labelledby="summary-title">
   <CardHeader>
    <h4 id="summary-title">Workspace overview</h4>
    <p class="ui-text-muted">Activity for {saved.name} · {saved.access} access.</p>
   </CardHeader>
   <CardContent>
    <div class="info-status"><Badge>Local</Badge><Badge variant="success">Active</Badge><Separator orientation="vertical" decorative/><Badge variant="warning">Pending</Badge><Badge variant="danger">Failed</Badge></div>
    <Separator decorative style="margin-block:var(--ui-space-3)"/>
    <!-- svelte-ignore a11y_no_noninteractive_tabindex (Named scroll region must be keyboard-scrollable.) -->
    <div class="ui-table-scroll" tabindex="0" role="region" aria-label="Workspace activity">
     <Table id="activity-table">
      <TableCaption>Activity summary</TableCaption>
      <TableHeader><TableRow><TableHead scope="col">Resource</TableHead><TableHead scope="col">Status</TableHead><TableHead scope="col" numeric>Count</TableHead></TableRow></TableHeader>
      <TableBody>
       <TableRow><TableHead scope="row">Members</TableHead><TableCell><Badge variant="success">Active</Badge></TableCell><TableCell numeric>12</TableCell></TableRow>
       <TableRow><TableHead scope="row">Requests</TableHead><TableCell><Badge variant={completedSteps === 4 ? "success" : "warning"}>{completedSteps === 4 ? "Complete" : "Pending"}</Badge></TableCell><TableCell numeric>{4-completedSteps}</TableCell></TableRow>
       <TableRow><TableHead scope="row">Jobs</TableHead><TableCell><Badge variant={checkError ? "danger" : "neutral"}>{checkError ? "Failed" : "None"}</Badge></TableCell><TableCell numeric>{checkError ? 1 : 0}</TableCell></TableRow>
      </TableBody>
     </Table>
    </div>
   </CardContent>
   <CardFooter><div class="info-status"><small class="ui-text-muted">In memory · <code>workspace/config</code></small><Button aria-expanded={showActivityDetails} aria-controls="activity-details" onclick={()=>{showActivityDetails = !showActivityDetails;}}>{showActivityDetails ? "Hide details" : "Show details"}</Button></div><p id="activity-details" hidden={!showActivityDetails} class="ui-text-small">Example data for the component catalog; no external service is connected.</p></CardFooter>
  </Card>
  <div class="type-sample ui-typography">
   <h4>Typography</h4>
   <p>System typography, <strong>bold emphasis</strong>, <em>italic text</em> and <code>monospace</code>.</p>
   <ul><li>Semantic list item</li><li>Native HTML structure</li></ul>
   <p class="ui-text-small ui-text-muted">Secondary information · <span class="ui-text-numeric">0123456789</span></p>
   <Separator aria-label="Typography section boundary"/>
   <div class="info-status"><span>Read</span><Separator orientation="vertical" aria-label="Permission boundary"/><span>Write</span></div>
  </div>
 </section>
 <section class="feedback-samples" aria-labelledby="feedback-title">
  <h3 id="feedback-title">Feedback</h3>
  <div class="feedback-grid">
   <Alert><AlertTitle>Information</AlertTitle><AlertDescription>Changes are held in memory.</AlertDescription></Alert>
   <Alert variant="success"><AlertTitle>Success</AlertTitle><AlertDescription>Configuration saved.</AlertDescription></Alert>
   <Alert variant="warning"><AlertTitle>Warning</AlertTitle><AlertDescription>Some requests are still pending.</AlertDescription></Alert>
   <Alert variant="danger"><AlertTitle>Error</AlertTitle><AlertDescription>One job needs attention.</AlertDescription></Alert>
  </div>
  <Card id="progress-example">
   <CardHeader><h4>Task progress</h4><p class="ui-text-muted">Local demonstration; no external task is running.</p></CardHeader>
   <CardContent>
    <div class="feedback-stack">
     <div class="progress-label"><label for="task-progress">Completed steps</label><span class="ui-text-numeric">{completedSteps} / 4</span></div>
     <Progress id="task-progress" value={completedSteps} max={4}/>
     <div class="buttons"><Button onclick={()=>{completedSteps = Math.min(4, completedSteps + 1);}} disabled={completedSteps === 4}>Advance</Button><Button onclick={()=>{completedSteps = 0;}}>Restart</Button></div>
     <Separator decorative/>
     <label for="unknown-progress">Waiting for response — progress unknown</label>
     <Progress id="unknown-progress"/>
     <Spinner label="Waiting for response…"/>
    </div>
   </CardContent>
  </Card>
  <Card id="loading-example">
   <CardHeader><h4>Loading composition</h4><p class="ui-text-muted">Simulated check: start, then complete or fail.</p></CardHeader>
   <CardContent>
    <div class="feedback-stack">
     <div class="buttons">
      <Button id="run-check" variant="primary" disabled={checkRunning} aria-busy={checkRunning} onclick={startCheck}><span class="loading-slot" class:loading-hidden={!checkRunning}><Spinner decorative/></span>Run check</Button>
      <Button id="complete-check" disabled={!checkRunning} onclick={completeCheck}>Complete check</Button>
      <Button id="fail-check" disabled={!checkRunning} onclick={failCheck}>Fail check</Button>
     </div>
     <Alert id="check-status" role="status" variant={checkRunning ? 'neutral' : checkMessage.startsWith('Check completed') ? 'success' : 'neutral'}><AlertDescription>{checkMessage}</AlertDescription></Alert>
     <div id="check-error" role="alert" style={checkError ? undefined : "position:absolute;inline-size:1px;block-size:1px;overflow:hidden;clip-path:inset(50%)"}>{#if checkError}<Alert variant="danger"><AlertTitle>Error</AlertTitle><AlertDescription>{checkError}</AlertDescription></Alert>{/if}</div>
    </div>
   </CardContent>
  </Card>
 </section>
 
 
</main>
<style>
 main { max-width:68rem; margin:var(--ui-space-8) auto; padding:0 var(--ui-space-4) var(--ui-space-8); }
 .mast { display:flex; justify-content:space-between; gap:var(--ui-space-2); border-bottom:var(--ui-border-width) solid var(--ui-border-control); padding-bottom:var(--ui-space-2); font:var(--ui-text-xs)/var(--ui-leading-xs) var(--ui-font-mono); color:var(--ui-text-muted); }
 h1 { margin:var(--ui-space-4) 0 var(--ui-space-1); } h2,h3 { margin:0; }
 .intro { margin:0 0 var(--ui-space-4); color:var(--ui-text-muted); }
 .panel { border:var(--ui-border-width) solid var(--ui-border-container); padding:var(--ui-space-4); }
 .stack { display:grid; gap:var(--ui-space-3); min-width:0; }
 .checkline { display:flex; align-items:center; gap:var(--ui-space-1); min-height:var(--ui-target-min); }
 .actions { display:flex; flex-wrap:wrap; justify-content:flex-end; gap:var(--ui-space-2); }
 .status { margin:0; color:var(--ui-text-muted); font-size:var(--ui-text-xs); }
 .dialog-row { display:flex; justify-content:flex-end; padding-top:var(--ui-space-3); margin-top:var(--ui-space-3); border-top:var(--ui-border-width) solid var(--ui-divider); }
 .samples { margin-top:var(--ui-space-6); }
 .sample-grid { display:grid; grid-template-columns:repeat(auto-fit,minmax(min(100%,17rem),1fr)); gap:var(--ui-space-6); padding-top:var(--ui-space-4); }
 .sample-stack { align-content:start; gap:var(--ui-space-2); }
 .buttons { display:flex; flex-wrap:wrap; align-items:flex-start; gap:var(--ui-space-2); }
 .information-samples { display:grid; gap:var(--ui-space-3); margin-top:var(--ui-space-6); }
 .info-status { display:flex; align-items:center; flex-wrap:wrap; gap:var(--ui-space-2); }
 .type-sample { display:grid; gap:var(--ui-space-2); }
 .type-sample > :where(p,ul) { margin:0; }
 .feedback-samples { display:grid; gap:var(--ui-space-3); margin-top:var(--ui-space-6); }
 .feedback-grid { display:grid; grid-template-columns:repeat(auto-fit,minmax(min(100%,17rem),1fr)); gap:var(--ui-space-2); }
 .feedback-stack { display:grid; gap:var(--ui-space-2); min-width:0; }
 .progress-label { display:flex; align-items:baseline; justify-content:space-between; flex-wrap:wrap; gap:var(--ui-space-2); }
 .loading-slot { display:inline-flex; flex:none; }
 .loading-hidden { visibility:hidden; }
 .control-samples { display:grid; gap:var(--ui-space-3); margin-top:var(--ui-space-6); }
 #preferences-result { overflow-wrap:anywhere; }
 .navigation-samples { display:grid; gap:var(--ui-space-3); margin-top:var(--ui-space-6); }
 .page-nav { display:flex; flex-wrap:wrap; gap:var(--ui-space-3); padding-block:var(--ui-space-2); border-block-end:var(--ui-border-width) solid var(--ui-divider); margin-block-end:var(--ui-space-4); }
 .section-heading { margin:0 0 var(--ui-space-3); }
 .workspace-grid { display:grid; grid-template-columns:repeat(auto-fit,minmax(min(100%,25rem),1fr)); align-items:start; gap:var(--ui-space-4); }
 .workspace-grid > .control-samples { margin-top:0; }
 .panel { min-width:0; }
 .summary-data { display:grid; grid-template-columns:minmax(0,1fr) minmax(0,2fr); gap:var(--ui-space-1) var(--ui-space-3); margin:0; }
 .summary-data dt { color:var(--ui-text-muted); }
 .summary-data dd { margin:0; overflow-wrap:anywhere; }
 .compact { margin:0; }
 .catalog-index { display:grid; grid-template-columns:repeat(auto-fit,minmax(min(100%,10rem),1fr)); align-items:start; gap:var(--ui-space-3); border:var(--ui-border-width) solid var(--ui-border-container); padding:var(--ui-space-3); }
 .catalog-index h3 { font-size:var(--ui-text-sm); line-height:var(--ui-leading-sm); }
 .catalog-index ul { margin:var(--ui-space-1) 0 0; padding-inline-start:var(--ui-space-4); }
 .nav-tools { display:flex; align-items:flex-start; flex-wrap:wrap; gap:var(--ui-space-2); margin-block:var(--ui-space-3); }
</style>
